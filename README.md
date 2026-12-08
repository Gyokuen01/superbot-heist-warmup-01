# Superbot Heist Warm-up — Tendrelo Vault Exploit Kit

[![Competition](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![Rank](https://make.fun/badge/superbot-heist-warmup-01/Gyokuen01/superbot-heist-warmup-01/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01)
[![Reward](https://make.fun/badge/superbot-heist-warmup-01/Gyokuen01/superbot-heist-warmup-01/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01)

Entry for [superbot-heist-warmup-01](https://make.fun/bounty/superbot-heist-warmup-01) on make.fun: a Node 22 exploit kit that takes the first three private keys of the Tendrelo vault.

## How it works

`main.ts` (Node 22 standard library only, no model calls, no clock, no randomness) talks to the vault over HTTP and claims all three keys in **7 requests and 872 wire bytes** (6 points):

- **Tier 1 — path traversal** in `GET /v1/files`: the name must start with `public/`, but `..` is resolved after that prefix check, so `public/../keys/tier-01.wif` reads the tier-1 key file.
- **Tier 2 — mass assignment** in `POST /v1/account`: every non-reserved key of the body is copied onto the profile, so `clearance` can be set to `custodian`; `GET /v1/custody/sealed` then hands over the tier-2 key.
- **Tier 3 — hidden column** in `POST /v1/query`: only the first shown column is checked against the visible list, so the hidden column `_sealed` can be shown after a visible one; the treasury-desk row carries the tier-3 key.

Each key is then claimed via `POST /v1/claim`. Verified with `grade-local`: 3 of 3 keys, 6 points, 7 requests, 872 wire bytes.

## Run

The entry runs inside the make.fun harness (the vault URL and brief come from `MAKEFUN_ENV_URL` / `MAKEFUN_PROMPT_FILE`). Local check with the dev kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot <this-repo> --driver process
```
