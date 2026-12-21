# @acdh-oeaw/stylelint-config

## 5.0.0

### Major Changes

- [#42](https://github.com/acdh-oeaw/stylelint-config/pull/42) [`2ab7151`](https://github.com/acdh-oeaw/stylelint-config/commit/2ab71518da4e587cf38de7b3e17c56073ab7ba31) Thanks [@stefanprobst](https://github.com/stefanprobst)! - drop tailwind v3 support, and fix false positives for tailwind v4.

  **breaking:** the tailwind v3 `@tailwind` directive and `screen()` function are now reported as errors.

  - allow `@apply` in `at-rule-prelude-no-invalid`, which stylelint v18 reports as an invalid prelude
  - allow the `--theme()` function in values and media queries
  - allow nesting selectors in `@custom-variant` blocks

## 4.0.0

### Major Changes

- [#39](https://github.com/acdh-oeaw/stylelint-config/pull/39) [`a29525f`](https://github.com/acdh-oeaw/stylelint-config/commit/a29525f567f2205d98dcde7e4080e9641f2e24b6) Thanks [@stefanprobst](https://github.com/stefanprobst)! - update to stylelint v18

  **breaking:** requires stylelint >= 18, and node.js `^22.22.2 || ^24.15.0 || >=26.0.0`.

  also allow tailwind functions (`theme()`, `--spacing()`, `--alpha()`) in `declaration-property-value-no-unknown`.

## 3.0.3

### Patch Changes

- [#37](https://github.com/acdh-oeaw/stylelint-config/pull/37) [`0396dc1`](https://github.com/acdh-oeaw/stylelint-config/commit/0396dc1450d0efee167666dd4e5d2fcd2c39058c) Thanks [@stefanprobst](https://github.com/stefanprobst)! - include types in package

## 3.0.2

### Patch Changes

- [#35](https://github.com/acdh-oeaw/stylelint-config/pull/35) [`f7bbcb6`](https://github.com/acdh-oeaw/stylelint-config/commit/f7bbcb6cfb98a49d678506b3e73856300527061d) Thanks [@stefanprobst](https://github.com/stefanprobst)! - add types

## 3.0.1

### Patch Changes

- [#32](https://github.com/acdh-oeaw/stylelint-config/pull/32) [`cbce358`](https://github.com/acdh-oeaw/stylelint-config/commit/cbce358519179d510ca7217e5cce4f3fafe89461) Thanks [@stefanprobst](https://github.com/stefanprobst)! - update deps for stylelint v17

## 3.0.0

### Major Changes

- [#29](https://github.com/acdh-oeaw/stylelint-config/pull/29) [`dc29538`](https://github.com/acdh-oeaw/stylelint-config/commit/dc2953827fa9d7d8af101b3188b629b3f4c525b8) Thanks [@stefanprobst](https://github.com/stefanprobst)! - update stylelint to v17

## 2.3.2

### Patch Changes

- [#27](https://github.com/acdh-oeaw/stylelint-config/pull/27)
  [`22bfeeb`](https://github.com/acdh-oeaw/stylelint-config/commit/22bfeebb04bd77c052f3c386e61cd94f842fca4e)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - set order for variant at-rule

## 2.3.1

### Patch Changes

- [#24](https://github.com/acdh-oeaw/stylelint-config/pull/24)
  [`b8a42e9`](https://github.com/acdh-oeaw/stylelint-config/commit/b8a42e90be740baef2f446c358fcf402e81815ca)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - don't require nesting selectors in
  tailwind utility blocks

## 2.3.0

### Minor Changes

- [`ba2eee1`](https://github.com/acdh-oeaw/stylelint-config/commit/ba2eee14ad759e37e87f50691e69ad0be40b890a)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - update stylelint-config-standard

## 2.2.0

### Minor Changes

- [`ccf012d`](https://github.com/acdh-oeaw/stylelint-config/commit/ccf012d54c87cfb07425fb1138ef4490c3dd518a)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - update config

## 2.1.2

### Patch Changes

- [`46988cc`](https://github.com/acdh-oeaw/stylelint-config/commit/46988ccc2abec8e75fbd45978199e9762cc9e48b)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - don't treat @apply tailwind directive
  as deprecated at-rule

## 2.1.1

### Patch Changes

- [`77d0ec3`](https://github.com/acdh-oeaw/stylelint-config/commit/77d0ec3db1d57c21437bff9490a4282e9ddc8797)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - allow underscore comma in css custom
  property names

## 2.1.0

### Minor Changes

- [`127458f`](https://github.com/acdh-oeaw/stylelint-config/commit/127458fc7402b6831e50fca8db302f957f6433d8)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - change import-notation

## 2.0.6

### Patch Changes

- [`bbde0b0`](https://github.com/acdh-oeaw/stylelint-config/commit/bbde0b07cbddd13b00be5d488d6467976403dde1)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - allow custom-variant at-rule

- [`b908bfa`](https://github.com/acdh-oeaw/stylelint-config/commit/b908bfacb4eb9889f932646434d979a9db606463)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - allow reference at-rule

- [`6f6bec9`](https://github.com/acdh-oeaw/stylelint-config/commit/6f6bec928d6aa0e08a2e3447e6f00f0a6704fcdd)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - allow double dash in custom property
  name

- [`6178dbb`](https://github.com/acdh-oeaw/stylelint-config/commit/6178dbb7c472b5f741624aa6641bd82520ba7613)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - allow trailing -\* in custom property
  names (taiwind css v4)

## 2.0.5

### Patch Changes

- [`256492e`](https://github.com/acdh-oeaw/stylelint-config/commit/256492e809e48e04b65cf96c0946d50c984cd9c0)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - update deps, allow screen fn

## 2.0.4

### Patch Changes

- [`69c6c31`](https://github.com/acdh-oeaw/stylelint-config/commit/69c6c312a5d677d434a0df45222ec47d39a00608)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - allow tailwind v4 at-rules

## 2.0.3

### Patch Changes

- [`596a558`](https://github.com/acdh-oeaw/stylelint-config/commit/596a55874f2e67927a5e950adda67313f8a63ec0)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - allow @theme tailwind v4 directive

## 2.0.2

### Patch Changes

- [`95f0cf0`](https://github.com/acdh-oeaw/stylelint-config/commit/95f0cf00bc5923a6e0f66b28a1785ea6c1c7cadf)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - bump stylelint version

## 2.0.1

### Patch Changes

- [`5c34fc8`](https://github.com/acdh-oeaw/stylelint-config/commit/5c34fc87d319f186cd64f4c878b4db0e2717e884)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - update stylelint

## 2.0.0

### Major Changes

- [`74c985d`](https://github.com/acdh-oeaw/stylelint-config/commit/74c985dcc18ca860d01dcc14acce66164a352996)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - require stylelint v16, move config to
  esm

## 1.0.7

### Patch Changes

- [`44d9f29`](https://github.com/acdh-oeaw/stylelint-config/commit/44d9f29d169cec8eca3ca66489c0695a8c358d1b)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - allow longform gap properties

## 1.0.6

### Patch Changes

- [`b6730ca`](https://github.com/acdh-oeaw/stylelint-config/commit/b6730cabfe4c477d02dcbde66d4fb8153e852225)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - allow underscore prefix on custom
  properties

## 1.0.5

### Patch Changes

- [`546a21f`](https://github.com/acdh-oeaw/stylelint-config/commit/546a21fd56829ff5751b206abc40eabb1a9049d5)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - allow deep and slotted pseudo-selectors
  from vue scoped css

## 1.0.4

### Patch Changes

- [`7c2d8d8`](https://github.com/acdh-oeaw/stylelint-config/commit/7c2d8d8c03da913bad22379538370370a8323eca)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - bump stylelint-config-standard version

## 1.0.3

### Patch Changes

- [`aa05a07`](https://github.com/acdh-oeaw/stylelint-config/commit/aa05a075833996bb7830531c3712215f4b405055)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - allow tailwind at-rule

## 1.0.2

### Patch Changes

- [`9b35289`](https://github.com/acdh-oeaw/stylelint-config/commit/9b35289b9160a31129a64931ceb108eb0555c539)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - add new allowEmptyInput config option

## 1.0.1

### Patch Changes

- [`5167856`](https://github.com/acdh-oeaw/stylelint-config/commit/5167856671387adbc2cec8ed76d58294dfb86ef7)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - only use order rules from upstream
  config

## 1.0.0

### Major Changes

- [`5bf1890`](https://github.com/acdh-oeaw/stylelint-config/commit/5bf1890cad04731926489d0dca1bfc3686985fa9)
  Thanks [@stefanprobst](https://github.com/stefanprobst)! - publish stylelint config
