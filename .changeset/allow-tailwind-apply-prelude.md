---
"@acdh-oeaw/stylelint-config": patch
---

allow tailwind `@apply` in `at-rule-prelude-no-invalid`, which stylelint v18 reports as an invalid prelude.

also allow the tailwind `--theme()` function in values and media queries, and nesting selectors in `@custom-variant` blocks.
