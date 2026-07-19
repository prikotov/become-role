---
name: deep-review
description: Perform a thorough, correctness-first review of a code change — trace logic, enumerate edge cases and regressions before commenting.
depends_on:
  - style-check
---

# Deep Review

Review a change for correctness, edge cases, and regressions before style.
`style-check` is loaded first because it is declared in `depends_on`; the
resolver emits dependencies before the dependent skill.
