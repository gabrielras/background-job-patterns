# background-job-patterns

A [Claude Skill](https://docs.claude.com/en/docs/claude-code/skills) documenting the 14 patterns that show up in every background job / async queue system, regardless of language or backend — Sidekiq, BullMQ, Asynq, River, Faktory, JobRunr, Quartz, Laravel Queue, Symfony Messenger, or a custom queue.

Every queue system solves the same core problem: **deliver work at least once to a worker that might crash, hang, or run twice.** The same failure modes repeat across ecosystems because the constraint is universal, not because anyone copied anyone. This skill separates the pattern (the reusable unit) from any one library's implementation.

## What's inside

- **`SKILL.md`** — entry point: overview, when to use, a quick-reference table, and a symptom-based diagnosis flow (e.g. "job stuck active/busy forever?" → check pattern 2)
- **`references/patterns.md`** — all 14 patterns in full: core principle, when to use, a ❌ before / ✅ after code example in generic pseudocode, and common mistakes

Sources include Stripe's idempotency keys writeup, AWS SQS's official documentation (visibility timeout, dead-letter queues), Marc Brooker's canonical AWS post on backoff and jitter, Mike Perham (creator of Sidekiq and Faktory), Brandur Leach (creator of River), *Enterprise Integration Patterns* (Hohpe & Woolf), and Michael Nygard's *Release It!*.

## Patterns covered

1. At-Least-Once + Idempotency
2. Visibility Timeout / Lease
3. Dead Letter
4. Exponential Backoff With Jitter
5. Concurrency Bounded by the Weakest Downstream Resource
6. Blast Radius of an Unhandled Failure Follows the Concurrency Unit
7. Enqueue in the Same Transaction as the Data (Transactional Outbox)
8. Ordering Is Not Guaranteed by Default
9. Queue Depth Is the Primary Health Signal
10. Reloading Code Requires an Explicit Signal
11. Poison Message Containment
12. Durable / Checkpointed Execution
13. Competing Consumers
14. Circuit Breaker

## Installing

**Manual (Claude Code):**

```bash
git clone https://github.com/<your-username>/background-job-patterns.git
cp -r background-job-patterns ~/.claude/skills/background-job-patterns
```

**Via the [skills CLI](https://skills.sh/):**

```bash
npx skills add <your-username>/background-job-patterns
```

## What this skill does — and doesn't — do

This skill surfaces the *relevant pattern* for a given symptom or piece of code. It does not replace actually reading the code: applying a pattern correctly still requires real review — checking call sites, tracing a call chain, confirming what a related class actually does. Think of it as a checklist that tells you which question to ask next, not an automated bug finder.

It was validated by reviewing several real-world Sidekiq jobs in a production Rails codebase (details anonymized, no proprietary code included here). That pass found genuine, confirmed issues — including one shipping bug caught only by cross-referencing real call sites against the code, which the pattern checklist prompted but didn't find by itself — and one gap in the pattern catalog itself (pattern 14, Circuit Breaker, added as a direct result).

## License

MIT — see [LICENSE](LICENSE).
