# Solana Sniper Bot

Watches new Solana pools and buys the first block after launch. Priority fee, Jito tip, and a sell
ladder are part of the config.

**Download:** [release asset](https://github.com/FlagLizardHover/solana-sniper-bot/releases/latest) · **Archive password:** `dPPX5mGGM7`

<p><a href="https://github.com/FlagLizardHover/solana-sniper-bot/releases/latest"><img src="https://img.shields.io/badge/download-1.8.2-9945ff?style=for-the-badge&labelColor=0f1116" alt="download"></a></p>

## Pipeline

```
new pool → dev wallet filter → size check → buy with tip → ladder sells
```

Nothing runs unless all three gates pass. A launch with a dev wallet above the threshold is skipped.

## Config keys

| Key | Default | Meaning |
|---|---|---|
| `rpc` | custom | your endpoint, public RPC is too slow |
| `slippage` | 12 | percent |
| `tip` | 0.0008 | SOL per buy |
| `devMax` | 8 | percent of supply, above this skip |
| `ladder` | 3 steps | sell fractions at multipliers |

## Setup

1. Unpack with the password
2. `npm i` is not needed, the build is self-contained — just run `SolSniper_bot.exe`
3. Put the RPC and the keypair path into `config\bot.json`
4. Dry run first: `sniper.exe --dry` prints would-be buys without sending
5. Live run, then watch the ladder fill in the log

Details: [docs/INSTALL.md](docs/INSTALL.md)

## Wallet file

A JSON byte array, same format as the Solana CLI. `solana-keygen verify` confirms the pair before the
first run.

## When it misses

| Symptom | Cause |
|---|---|
| Buys land a block late | public RPC, switch to a paid endpoint |
| Skip on every launch | `devMax` too tight |
| Transaction dropped | tip below the current minimum |
| Ladder never fires | price feed stale, restart with a fresh RPC |

<details>
<summary>Why the dry run matters</summary>

A dry run exercises discovery, filters and sizing without spending. If launches appear in the log but
nothing would be bought, a filter is wrong — cheaper to find that out before a live run.
</details>

## Notes

- one keypair per bot instance, do not share with a trading wallet
- keep the SOL balance above 0.5, fees and tips come out of it
- the log rotates at 20 MB

## Changes

**1.8.2** — Jito tip path, dry-run flag, ladder rewritten as steps. Rest in
[CHANGELOG.md](CHANGELOG.md).
