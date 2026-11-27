---
name: principle-design-for-rollback-and-mixed-versions
description: "Apply when a change touches anything stored or shared between components: a record, a setting, a wire format, a route. Ask what the previous version does with it, and what happens when old and new run side by side in either order."
disable-model-invocation: true
---

# Design for Rollback and Mixed Versions

A change to stored or shared state is deployed gradually and sometimes undone. Design for the previous version reading what the new one wrote, and for both running at once.

- For each new field, record, or setting, say what the previous version does with it: ignores it, rejects it, or rewrites the record without it.
- Keep what must survive a rollback in a place the previous version never rewrites.
- Either side can be deployed first. Add the reader before the writer, and remove the old path in a later change.
- Test with the real previous build against data the new build wrote, not with a description of it.

The test: roll back, let the old version touch the data, roll forward. If a limit, a link, or a count changed, the design depends on deploy order.
