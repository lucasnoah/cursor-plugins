---
name: principle-encode-lessons-in-structure
description: "Apply when you catch yourself writing the same instruction a second time, notice a recurring correction, or are about to write that something must not happen. Encode the rule as a lint, metadata flag, runtime check, script, or missing permission instead of more text."
disable-model-invocation: true
---

# Encode Lessons in Structure

A rule that must hold is enforced by construction, not by instruction. Do not wait for the second time when the rule is a prohibition: remove the means the first time.

- For code: a lint, a type that cannot hold the bad state, a check in the path that fails.
- For an agent or a person: take the tool or the permission away. A "do not" in a prompt or a brief can be ignored, and you learn that only afterwards.
- Say in the report which is holding, the structure or the instruction. Where only the instruction can hold, audit afterwards and say so.

If the lesson needs judgment and cannot be encoded, make the instruction more prominent and add an example of the failure mode.

**Corollary:** If the fix is structural, only use the structural fix. The instruction is the symptom.
