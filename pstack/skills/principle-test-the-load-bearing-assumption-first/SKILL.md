---
name: principle-test-the-load-bearing-assumption-first
description: "Apply when starting multi-step work whose design depends on something not yet shown to work. Name the assumption the rest stands on and test it with the cheapest spike before building the parts that support it."
disable-model-invocation: true
---

# Test the Load-Bearing Assumption First

Before building the supporting parts of a design, ask what must be true for the design to work, and what the cheapest way to find out is. Run that test first.

- Write the assumption down as one sentence, where the plan lives. If the plan names none, look for the part nobody has run yet: a new integration, a performance target, a model or person doing a job, a migration path.
- Spike it in scratch, as small as will answer the question. Stub or fake everything the answer does not depend on.
- Report the spike as one run supporting one claim. Say what it does not show.
- Reorder the plan on the result. A spike that fails early is the cheap outcome.

Work with no unproven assumption needs no spike: say that in one line and build.

The test: point at the step the plan cannot survive without. If that step has never been run, it is next.
