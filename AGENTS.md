# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **`assets/` is Docker build context, not a mounted asset directory.** The `Dockerfile` `COPY`s its files into the image, so editing one needs an image rebuild (`make x86`), not a service restart.
- **Change `/data/wg0.conf` through its renderer in `startos/utils.ts`**, never on disk: `main.ts` rewrites the file from `store.json` on every start.
- **`startos/utils.ts` and `startos/statistics.ts` must not import the SDK or the i18n runtime.** `tests/` loads them directly under `node --test`, which `make javascript/index.js` runs after the type-check.
