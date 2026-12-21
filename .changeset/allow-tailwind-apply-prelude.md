---
"@acdh-oeaw/stylelint-config": major
---

drop tailwind v3 support, and fix false positives for tailwind v4.

**breaking:** the tailwind v3 `@tailwind` directive and `screen()` function are now reported as errors.

- allow `@apply` in `at-rule-prelude-no-invalid`, which stylelint v18 reports as an invalid prelude
- allow the `--theme()` function in values and media queries
- allow nesting selectors in `@custom-variant` blocks
