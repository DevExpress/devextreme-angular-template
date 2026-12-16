## Dependency audit alerts

Notes for the `resolve-audit-alerts` skill: fixing `pnpm audit` alerts with lockfile updates and scoped overrides.

### Conventions
- Commit message and PR title: `security: Fix pnpm audit alerts`, or something more specific for a single change, e.g. `security: Update semver (GHSA-rfgr-cjwv-66j6)`.
- PR: assign it to yourself, with no reviewers or labels. CODEOWNERS requests reviews.

### Checks CI runs
- `pnpm run build`. The deploy workflow runs the production build; CI runs no tests or lint.

### Known quirks
- Update `"@angular/*"` together: the packages share one version and pin each other as peers. Angular also pins some dependencies exactly (`@angular/build` 22.3.1 pins vite 8.3.8, esbuild 0.28.2 and piscina 5.3.2; Angular 22.2.x pinned semver 7.8.5). An advisory in one of those is fixed by an Angular release within the `^22.x` range, or else by an override.
- `devextreme-schematics` pulls in `@angular-devkit/core` 20.x, which pins `picomatch` 4.0.4 exactly. That's the patched version for GHSA-3v7f-55p6-f55p and GHSA-c2c7-rcm5-vvqj, so it needs no override.
- `pnpm peers check` reports two unmet peers that aren't regressions (2026-12-16):
  - `@emnapi/core` and `@emnapi/runtime` 2.0.0-alpha.6, wanted by `@napi-rs/wasm-runtime`: `@oxc-parser/binding-wasm32-wasi` (via `@angular/build` 22.3.x) pins them outside its own peer range. `@angular/build` lists that binding as an optional dependency with no `cpu`/`os` restriction, so it's installed everywhere. But oxc-parser loads it only as a fallback, when no native binding loads or when `NAPI_RS_FORCE_WASI` asks for it.
  - The optional `chokidar ^4` peer of `@angular-devkit/core` 20.x, pulled in by devextreme-schematics.
