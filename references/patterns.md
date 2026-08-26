# Background Job / Queue Patterns

14 patterns, each with a core principle, when to use it, a ❌ BEFORE / ✅ AFTER
code block in generic pseudocode (deliberately not tied to any one
language), and common mistakes. The pseudocode is the product — any real
stack just swaps the syntax; the shape of the pattern doesn't change.


## 1. At-Least-Once + Idempotency

**Also known as:** Idempotent Receiver (Enterprise Integration Patterns).

**Core principle:** every queue consumer runs in "this might execute more
than once" mode — treat that as a design requirement, not a rare edge case.

**When to use:** any job with an external side effect that must not
duplicate (charging a card, sending an email, incrementing a counter,
creating a resource).

```
❌ BEFORE
function chargeCustomer(orderId):
    order = Order.find(orderId)
    PaymentGateway.charge(order.total)

✅ AFTER
function chargeCustomer(orderId):
    order = Order.find(orderId)
    if order.charged: return
    PaymentGateway.charge(order.total, idempotencyKey: "order-" + order.id)
    order.charged = true
```

**Common mistakes:**
- ❌ Trusting "the queue only delivers once" — no queue guarantees that.
- ✅ Treating every execution as if it could be the second one.


## 2. Visibility Timeout / Lease

**Core principle:** every "in progress" job needs a deadline — with no
deadline, a dead worker leaves the job stuck forever; with too short a
deadline, a slow worker loses the job to someone else mid-work.

**When to use:** when deciding a job's lock/lease timeout.

```
❌ BEFORE — no lease, job stalls forever if the worker dies
worker.reserve(job)      # job disappears from the queue
worker.process(job)      # if the worker dies here, no one else can pick it up
worker.complete(job)

✅ AFTER — lease with renewal
lease = worker.reserve(job, timeout: 30s)
while processing:
    lease.renew()          # signals "still alive" before the timeout expires
worker.complete(job)        # releases the reservation
# if the worker dies without renewing, the lease expires and another worker claims it
```

**Common mistakes:**
- ❌ Lease shorter than the job's real worst-case duration → the job gets
  "stolen" by another worker while the original is still processing.
- ✅ Lease sized to the worst case, or an automatic heartbeat built in.


## 3. Dead Letter

**Also known as:** Dead Letter Channel (Enterprise Integration Patterns).

**Core principle:** permanent failure needs an inspectable destination —
not infinite retry, not silent drop.

```
❌ BEFORE — retries forever
loop:
    try: process(job)
    catch: requeue(job)

✅ AFTER — cap + separate destination
if job.attempts >= MAX_ATTEMPTS:
    deadLetterQueue.push(job)
else:
    requeue(job, delay: backoff(job.attempts))
```

**Common mistakes:**
- ❌ A dead letter no one monitors — it becomes a trash can, not an alarm.
- ✅ An active alert firing whenever something lands in the dead letter.


## 4. Exponential Backoff With Jitter

**Core principle:** plain backoff is deterministic — every failing
instance computes the same delay and retries in a synchronized wave,
hitting the system again at the exact moment it was already under stress.

```
❌ BEFORE — synchronized across every client
delay = base * (2 ^ attempt)

✅ AFTER — full jitter
delay = random(0, min(cap, base * (2 ^ attempt)))
```

**Common mistakes:**
- ❌ The same delay formula on every failing client.
- ✅ Enough randomness to spread the retries out over time.


## 5. Concurrency Bounded by the Weakest Downstream Resource

**Core principle:** a fast worker waiting on a slow resource isn't "fast"
— it's a hidden queue with no visibility into it.

```
❌ BEFORE — sized only by the worker's CPU
worker.concurrency = 50
database.pool = 10               # nobody checked whether these match

✅ AFTER — sized by the weakest link
database.pool = 50                 # adjusted to the real concurrency
worker.concurrency = min(50, database.pool)
```

**Common mistakes:**
- ❌ Sizing concurrency only by the worker's available CPU.
- ✅ Sizing it by the SMALLEST resource in the whole chain — database,
  external API, memory, whichever is tightest.


## 6. Blast Radius of an Unhandled Failure Follows the Concurrency Unit

**Core principle:** how much damage an unhandled failure does depends on
WHICH execution unit it happened in — a process, a thread, or a lighter
unit sharing a process. Intuition carried over from one model to another
gets this exact point wrong.

```
❌ BEFORE — assumes the failure only affects the current job
function processJob(job):
    riskyWork(job)   # no handling: in lightweight units that share a
                       # process, this can kill EVERY job in flight,
                       # not just this one

✅ AFTER — failure contained at the right unit
function processJob(job):
    try:
        riskyWork(job)
    catch error:
        markJobFailed(job, error)   # process survives, only this job fails
```

**Common mistakes:**
- ❌ Assuming "every job runs isolated" without confirming that for the
  actual runtime in use.
- ✅ Always handling errors at the outermost layer of each execution
  unit — and knowing, deliberately, what that unit is.


## 7. Enqueue in the Same Transaction as the Data (Transactional Outbox)

**Core principle:** if a job can, in theory, fire before its data exists —
or never fire at all after a mid-write crash — it eventually will, under
real load.

```
❌ BEFORE — job enqueued outside the transaction
transaction:
    order.save()
transaction.commit()
queue.enqueue(ChargeJob, order.id)   # if the process dies right here,
                                        # the job is never enqueued

✅ AFTER — job guaranteed together with the data
transaction:
    order.save()
    queue.enqueue(ChargeJob, order.id)  # same transaction: both commit
                                           # together, or neither does
transaction.commit()
```

**Deeper mechanism:** when the queue lives in the same database, isolation
itself becomes the gatekeeper — a consumer reading under `REPEATABLE READ`
simply cannot see a job whose transaction hasn't committed yet. That's not
just race protection, it's free orchestration: no job ever fires early,
and a crash right after commit can't drop it, because the row is already
durably there.

**Common mistakes:**
- ❌ Enqueuing the job outside the transaction "to be faster."
- ✅ If the queue doesn't share a transaction with the database, use the
  outbox pattern: record the intent in the same transaction, publish it
  for real afterward.


## 8. Ordering Is Not Guaranteed by Default

**Core principle:** the queue delivers the work, not the order — treat
ordering as a separate feature, never as a free assumption.

```
❌ BEFORE
queue.enqueue(UpdateBalance, amount: +100)
queue.enqueue(UpdateBalance, amount: -30)
# nothing guarantees they run in that order

✅ AFTER
queue.enqueue(UpdateBalance, amount: +100, orderingKey: account.id)
queue.enqueue(UpdateBalance, amount: -30, orderingKey: account.id)
# the same ordering key forces sequential processing only among themselves
```

**Common mistakes:**
- ❌ Assuming order just because "I enqueued it in that order."
- ✅ Using an explicit ordering key when order genuinely matters.


## 9. Queue Depth Is the Primary Health Signal

**Core principle:** a growing queue is the real alarm — worker CPU/memory
measure something else entirely and can look fine while it's not.

| Observed signal | What it actually says |
|---|---|
| Worker CPU at 90% | might just be processing fast — no problem |
| Queue depth growing for several minutes straight | the system is losing ground — a real alarm |
| Age of the oldest message rising | same alarm, even more direct |

**Common mistake:** alerting only on worker CPU/memory and discovering
the real backlog only once a user complains.


## 10. Reloading Code Requires an Explicit Signal

**Core principle:** a long-running worker has no idea the world changed
until something tells it explicitly — a deploy by itself is not a
notification.

```
❌ BEFORE
deploy(newCode)
# workers keep running old code until they crash or restart on their own

✅ AFTER
deploy(newCode)
signalWorkersToRestart()   # explicit, coordinated signal
# each worker finishes its current job, then restarts with the new code
```

**Common mistakes:**
- ❌ Assuming "the deploy went out" already means "workers are updated."
- ✅ An explicit, graceful restart that lets the in-flight job finish first.


## 11. Poison Message Containment

**Core principle:** a job that fails validation repeatedly ("this job
throws the same error every time") is a different problem from a job that
crashes the worker every time it runs — conflating the two categories
hides the more serious one.

```
❌ BEFORE — treats both causes the same way
if job.attempts >= MAX:
    deadLetter(job)

✅ AFTER — separate categories
if job.workerCrashCount >= 3:
    deadLetter(job, reason: "poison")     # different, urgent investigation
elif job.attempts >= MAX:
    deadLetter(job, reason: "exhausted")
```

**Common mistake:** a job that repeatedly crashes the process is
indistinguishable, in the report, from a job that's simply failing
normally.


## 12. Durable / Checkpointed Execution

**Core principle:** a long job with no checkpoint is a bet that it will
never be interrupted mid-run — a bad bet under frequent deploys.

```
❌ BEFORE
function processAMillionRows():
    for row in allRows:
        process(row)
    # interrupted midway -> starts over from zero next attempt

✅ AFTER
function processAMillionRows(cursor):
    for row in rowsAfter(cursor):
        process(row)
        saveCheckpoint(row.id)   # interrupted here, resumes exactly here
```

**Common mistake:** treating "this job takes too long" as a pure
performance problem when it's actually a missing-checkpoint problem —
making it faster doesn't fix this, it just postpones the same problem to
the next deploy.


## 13. Competing Consumers

**Source:** Enterprise Integration Patterns (Hohpe & Woolf).

**Core principle:** multiple workers competing for the same queue is how
you scale throughput — but it's opt-in for point-to-point delivery only,
and it costs you strict global ordering the moment you turn it on.

**When to use:** a single worker can't keep up with the enqueue rate.

```
❌ BEFORE — single worker, throughput capped by one process
worker.listen(queue)

✅ AFTER — N workers competing for the same queue
for i in 1..N:
    spawn worker.listen(queue)
# the broker (or the queue's own locking) hands each message to exactly
# one worker; no two workers ever process the same message
```

**Common mistakes:**
- ❌ Assuming more consumers always means more throughput — in
  partitioned systems, consumer count is capped by partition count; extra
  consumers just sit idle.
- ✅ Pairing this with pattern 8 (ordering): competing consumers and
  strict ordering are in direct tension — you get one or the other per
  ordering key, never both globally.


## 14. Circuit Breaker

**Source:** Michael Nygard, *Release It!*; Martin Fowler — "CircuitBreaker"
(martinfowler.com/bliki/CircuitBreaker.html).

**Core principle:** retrying against a dependency that's already down
doesn't help it recover — it adds load to a system that's already
failing, and burns the caller's own retry budget on calls that can't
possibly succeed.

**When to use:** any job calling an external dependency (payment
provider, third-party API) that can go down for an extended period, not
just a single transient blip.

```
❌ BEFORE — every call retries against the dependency, even while it's down
function callProvider(request):
    return ProviderAPI.call(request)   # times out or fails, retried every
                                          # time regardless of provider state

✅ AFTER — breaker opens after repeated failures, short-circuits the rest
breaker = CircuitBreaker(threshold: 10, cooldown: 600s)

function callProvider(request):
    if breaker.isOpen():
        raise CircuitOpenError   # fails fast, no network call, no wait
    try:
        result = ProviderAPI.call(request)
        breaker.recordSuccess()
        return result
    catch error:
        breaker.recordFailure()   # opens the breaker after `threshold` failures
        raise
```

**Related:** complements pattern 4 (backoff + jitter) for transient
failures and pattern 11 (poison message) for job-level failures — the
breaker protects the shared dependency itself, not just the individual
retrying job.

**Common mistakes:**
- ❌ Treating a circuit-open error like a normal job failure — it should
  short-circuit the retry loop, not consume another attempt against a
  dependency you already know is down.
- ✅ One breaker shared per dependency (not per job instance), so
  failures from many concurrent jobs calling the same provider trip the
  breaker together.
