# Working on Gisthalt Newsroom

Read `README.md` for setup and the pipeline.

## Certification

The composer only picks layouts whose fingerprint in `fixtures/passing.json` matches the current source. Edits have a wide effect:

- `packages/design/src`, `packages/render/src`, `packages/render/assets` or `fixtures`: every layout of every brand loses certification.
- `brands/<key>` source: every layout of that brand loses certification.
- One entry in `brands/<key>/layouts.json`: only that layout.

This includes comment and import-only edits, so do not tidy those folders in passing. The error is `no certified layout for <brand>/<archetype>`. Recertify inside the Linux image, look at the artwork, then commit `fixtures/passing.json`:

```sh
docker compose build renderer
docker compose run --rm -v "${PWD}/fixtures:/app/fixtures" renderer pnpm golden --update
```

macOS renders do not count: the manifest must say `"runtime": "linux"`.

## Checks

- `pnpm typecheck` and `pnpm test:unit` run natively in seconds. Use them while working.
- `pnpm test` and `pnpm golden` need the Linux image. The full matrix is 924 renders, so narrow it with `--layout=<brand>/<archetype>/<layout>`.
- `fixtures/goldens/` is gitignored. CI renders without a baseline, so pixel drift is only caught locally.
