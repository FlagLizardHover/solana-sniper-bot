# Install

## Need

- Windows 10 / 11 x64
- a dedicated RPC endpoint, the public one is unusable for sniping
- a funded keypair, 0.5 SOL minimum

## Steps

1. Unpack with the README password
2. Open `config\bot.json`
3. Fill `rpc`, `keypair`, `tip`, `devMax`, `ladder`
4. Verify the keypair: `solana-keygen verify <pubkey> <keyfile>`
5. Dry run: `SolSniper_bot.exe --dry`, confirm filters behave
6. Live run: `SolSniper_bot.exe`

## Config example

```json
{
  "rpc": "https://your-endpoint",
  "keypair": "C:\\keys\\bot.json",
  "slippage": 12,
  "tip": 0.0008,
  "devMax": 8,
  "ladder": [{ "at": 1.6, "sell": 40 }, { "at": 2.4, "sell": 40 }, { "at": 4, "sell": 20 }]
}
```

## Logs

`logs\sniper.log`, rotates at 20 MB. Every skipped launch prints the reason and the measured value.

## Problems

- Late blocks: endpoint latency, use a paid RPC near the validator
- Everything skipped: `devMax` too low
- Dropped transactions: raise `tip`
- Keypair error: file resaved by an editor, regenerate or re-export
