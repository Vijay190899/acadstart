# ADR-0007: Gates are passed on evidence, not by calendar dates

- **Status:** Accepted
- **Date:** 2026-12-30

## Context
The November plan tied every gate to a date, working back from a June 2027 go-live. Work paused for over a month, and the dates stopped meaning anything. A dated gate that is missed invites one of two bad choices: lower the bar, or pretend the date still holds.

## Decision
- **The roadmap is a sequence of stages.** Each stage ends at a gate with evidence criteria, and a stage starts only when the gate before it is passed.
- **No calendar deadlines in the plan.** Dates appear only as facts about the outside world:
  - when a law takes effect;
  - when a price changes;
  - when the academic year starts.
- **Seasonal constraints stay:**
  - a pilot starts at the beginning of a term;
  - data is imported before the summer vacation;
  - a new fee module never goes live during the first fee collection of the year.
- **Effort, not dates:** durations that drive planning (for example, a security audit takes about 5–7 weeks) are recorded as effort in [PLAN.md](../PLAN.md).
- **The order holds:** no real child data enters the system until the readiness gate is passed.

## Consequences
- The plan can pause and resume without being rewritten.
- The pilot's start term is chosen when the build and readiness stages are close to done, not set in advance.
- Without dates, it is easy to drift. A gate that is not being worked towards should be written down as paused, not left silent.
