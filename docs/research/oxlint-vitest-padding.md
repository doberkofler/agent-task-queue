# Oxlint Vitest padding rules

**Recommendation:** Turn off `vitest/padding-around-all` and `vitest/padding-around-expect-groups` for this repository. Keep the individual hook, suite, and test-block rules at their existing severity. They preserve the visual structure the tests already use; mandatory assertion padding adds whitespace even where it interrupts a read-and-check sequence. Keeping both reporting rules would diagnose the same assertion boundary twice.

## What changed

- The working tree upgrades Oxlint from 1.89.0 to 1.96.0 ([package.json](../../package.json)). Oxlint's [1.96.0 release notes](https://github.com/oxc-project/oxc/releases/tag/oxlint_v1.96.0) list six new Vitest padding rules, including the two reporting here. `afterAll` and `test` padding were already available ([changelog](https://github.com/oxc-project/oxc/blob/oxlint_v1.96.0/npm/oxlint/CHANGELOG.md)).
- Oxlint enables the `correctness` category by default and the [Vitest plugin is opt-in](https://oxc.rs/docs/guide/usage/linter/plugins.html#supported-plugins). The [rule catalog](https://oxc.rs/docs/guide/usage/linter/rules.html) lists the padding family as fixable `style`, off by default. This repository enables both the Vitest plugin and `style: 'error'` ([oxc.config.ts, lines 21–30](../../oxc.config.ts#L21-L30)), so newly implemented style rules become errors through the [category configuration](https://oxc.rs/docs/guide/usage/linter/config.html#enable-groups-of-rules-with-categories).
- In [Oxlint 1.96.0's implementation](https://github.com/oxc-project/oxc/blob/oxlint_v1.96.0/crates/oxc_linter/src/rules/shared/jest_vitest/padding_around_all.rs#L59-L82), `padding-around-all` independently checks the same boundaries as the seven individual rules: four hooks, `describe`, tests, and assertion groups. Disabling just the assertion rule leaves the aggregate check active. The [assertion rule](https://github.com/oxc-project/oxc/blob/oxlint_v1.96.0/crates/oxc_linter/src/rules/shared/jest_vitest/padding_around_expect_groups.rs#L8-L24) separates runs of `expect` or `expectTypeOf` from surrounding statements without splitting consecutive assertions of the same kind.
- [`@vitest/eslint-plugin` preset source](https://github.com/vitest-dev/eslint-plugin-vitest/blob/944f2a3f67b765bb2ffb42bf082fcb290d7de4d6/src/index.ts) omits all eight padding rules from `recommended`. Its opt-in `all` preset sets all eight to `warn`. Its [aggregate implementation](https://github.com/vitest-dev/eslint-plugin-vitest/blob/main/src/rules/padding-around-all.ts) likewise applies the component checks itself.

## Fit with this repository

The local Oxlint run reported **164 errors at 82 distinct locations in all seven test suites**: one diagnostic from each of the two rules at every location. `pnpm exec oxlint -A vitest/padding-around-all -A vitest/padding-around-expect-groups` exited 0 with the individual block rules still active. `pnpm exec oxfmt --check test` passed as written. Oxfmt's [configuration reference](https://oxc.rs/docs/guide/usage/formatter/config-file-reference.html) has no Vitest-aware padding option; the lint rule adds a separate whitespace requirement.

Tests already separate hooks, suites, and cases with blank lines. Inside a test, spacing serves different purposes. In [test/cli.test.ts, lines 32–38](../../test/cli.test.ts#L32-L38), a blank line after `runCli` would make the action/assertion boundary explicit. In [test/runner.test.ts, lines 177–186](../../test/runner.test.ts#L177-L186), each log lookup and immediate assertion belongs together; the existing blank line separates the two log files. The readability gain is contextual, while enabling assertion padding requires a whitespace-only change across all seven suites.

## Public configurations

| Project | Evidence |
| --- | --- |
| [TanStack Query](https://github.com/TanStack/query/blob/7e97304c0d719e8a5b45816adf1ca21b7b752d6d/oxlint.config.ts#L169-L248) | Its test override explicitly enables the six hook, suite, and test-block checks at `error` via the `@vitest/eslint-plugin` bridge. It applies the plugin's recommended rules and does not add either assertion padding or the aggregate in that override. |
| [Scaleway Ultraviolet](https://github.com/scaleway/ultraviolet/pull/7207) | A merged change promoted native `vitest/padding-around-test-blocks` from `warn` to `error` and fixed 107 violations, per the PR. This is evidence for test-block spacing. |
| [Vite](https://github.com/vitejs/vite/blob/b8c8270f3f01a9dbf02c336e7468bf6f1df0f5ad/oxlint.config.ts) | Enables native Vitest linting and explicitly selects some style rules, such as matcher preferences. Only `correctness` is enabled as a category; the reviewed configuration does not opt into the padding rules. |
| [Vitest ESLint plugin itself](https://github.com/vitest-dev/eslint-plugin-vitest/blob/main/eslint.config.ts) | Uses its own `recommended` preset and adds no padding rules in its root lint config. |

These are illustrative config snapshots. They establish deliberate adoption of block padding and show that the full family is optional. They do not measure adoption rates or establish that projects elsewhere avoid assertion padding.
