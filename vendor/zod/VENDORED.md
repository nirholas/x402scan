# zod 3.25.76 (vendored)

This is the published `zod@3.25.76` npm package with the fix for
[GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5) (CVE-2023-54404)
backported from zod 4.6.6. zod 3 has no patched release, and several dependencies
(`@x402/*` 2.11, `@coinbase/x402`, `@coinbase/cdp-sdk` 1.40, `x402`, `@reown/appkit-wallet`)
still require it. `apps/scan` also imports it as `zod3`.

## What changed

Upstream fix: colinhacks/zod@a0ebf970 ("check array, set and map size bounds before parsing
elements"). Before it, `.max()`, `.length()` and `.size()` ran only after every element was
parsed, so an oversized input built one issue per bad element and could exhaust memory.

- `v3/types.js`, `v3/types.cjs` (the `zod`/`zod/v3` API): `ZodArray` returns as soon as an input
  is over `.max()` or longer than `.length()`, and `ZodSet` does the same for `.max()`, before
  any element is parsed.
- `v4/core/schemas.js`, `v4/core/schemas.cjs` (the `zod/v4` and `zod/v4-mini` API bundled in
  3.25): `$ZodArray`, `$ZodMap` and `$ZodSet` run their leading upper-bound size checks before
  parsing elements, as in 4.6.6.

Inputs within bounds parse exactly as before. An oversized input now fails with a single
`too_big` issue instead of the bound issue plus one issue per bad element.

The `src/` TypeScript sources, build scripts and the `@zod/source` export condition are
left out; everything else is the published package unchanged.

## Wiring

- `pnpm-workspace.yaml` overrides `zod@<4.0.0` to `file:vendor/zod`.
- `apps/scan/package.json` points its `zod3` alias at this directory.

Remove both once nothing in the lockfile depends on zod 3.

## License

MIT, see [LICENSE](LICENSE). Copyright (c) 2025 Colin McDonnell.
