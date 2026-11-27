---
name: principle-unknown-is-not-absent
description: "Apply when code reads, lists, samples, or defaults anything: a query, a file, a remote call, an optional input. A read has three outcomes (present, absent, not known), and a failed or partial read must never look like an empty one."
disable-model-invocation: true
---

# Unknown Is Not Absent

Every read has three outcomes: present, absent, and not known. Give the third its own value in the type, and make callers handle it.

- A failed, timed-out, truncated, or sampled read is not known. It never returns an empty result, a zero, or `false`.
- An empty or missing input never means "everything". The default is the narrowest behavior, and the widest needs an explicit choice.
- A success exit is not a success. Read the status the callee reports inside its output.

The test: break the read (unreachable source, cut list, cancelled call). If the caller now reports "none found" or "all good", the unknown leaked.
