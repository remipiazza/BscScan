# Discord BSC Token Balance Bot — Detailed Guide

This document explains **what the `index.js` script does**, how it is configured, and how to run it in production.  
The bot posts **BEP‑20 token balances** (e.g., USDT on BSC) for one or more wallet addresses **on demand** (chat command) and **on schedule** (08:00, 14:00, 20:00). It talks to the BSC network via **direct JSON‑RPC** using `ethers.js` (no Etherscan dependency).

---

## Key Features

- **Prefix-only commands**: global prefix (e.g., `!bscscan`) followed by a sub‑command per token key:  
  - `!bscscan help` — shows commands  
  - `!bscscan adas` — fetches balance for token key `adas`  
  - `!bscscan dogegrid` — fetches balance for token key `dogegrid`
- **Multi-token configuration** via a `TOKENS` map:
  - Per-token **contract address**, **decimals**, **symbol/name**
  - Per-token **wallet override** (or falls back to `DEFAULT_WALLET_ADDRESS` from `.env`)
  - Per-token **target channels** (array of channel IDs) for automatic posts
  - Per-token **scheduler toggle** (`enableScheduler: true|false`)
- **Scheduler** (`node-cron`) runs at **08:00, 14:00, 20:00** (server local time) and posts each configured token’s balance to its channel list.
- **Direct RPC** with `ethers.js` (`JsonRpcProvider`) and a **minimal ERC‑20 ABI** (`balanceOf`).
- **Checksum normalization** for both **contract** and **wallet** addresses to avoid “bad address checksum” errors.
- Works with **Message Content Intent** (no slash commands required).

---

## How It Works (flow)

1. **Startup**
   - Loads environment variables (`dotenv`) and builds a Discord client with the intents:
     - `Guilds`, `GuildMessages`, `MessageContent`.
   - Reads the **global scheduler flag** (`ENABLE_SCHEDULER`) and the **token map** (`TOKENS`).
   - On `ready`:
     - Logs the effective configuration.
     - If scheduler is enabled, registers a cron job: `0 8,14,20 * * *` (server local time).

2. **Balance Fetch**
   - Creates an `ethers.providers.JsonRpcProvider` using `BSC_RPC_URL` (e.g., `https://bsc-dataseed.binance.org/`).
   - For a given token key:
     - Picks the **wallet address** (`token.wallet` or `DEFAULT_WALLET_ADDRESS`).
     - Normalizes **wallet** and **contract** to **checksummed addresses**.
     - Instantiates an `ethers.Contract` with **ERC‑20 ABI** and calls `balanceOf(wallet)`.
     - Formats the result with `ethers.utils.formatUnits(raw, token.decimals)`.
   - Returns a structured object: `{ symbol, name, humanReadable, raw, address, contract, chainId }`.

3. **Commands**
   - The bot listens for messages that **start with the long prefix** (e.g., `!bscscan ...`).
   - `help`: lists available token keys and which wallet each uses.
   - `<tokenKey>`: if the key exists in `TOKENS`, fetch and display that token’s balance.

4. **Scheduled Posts**
   - At 08:00, 14:00, 20:00, for each token where scheduling is **enabled**:
     - Fetch balance as above.
     - Post the result into **all channels** listed in that token’s `channels` array.
   - **Per-token override**: `enableScheduler: false` skips that token even if the **global** scheduler is on.

---

## Configuration

### Environment (`.env`)

```ini
# Discord
DISCORD_TOKEN=your_discord_bot_token
# Command prefix (defaults to !bscscan)
PREFIX=!bscscan

# BSC RPC
BSC_RPC_URL=https://bsc-dataseed.binance.org/
CHAIN_ID=56

# Default wallet if a token doesn't define its own
DEFAULT_WALLET_ADDRESS=0xYourWalletHere

# Global scheduler switch (true/false)
ENABLE_SCHEDULER=true
```

> Tip: Keep `.env` restricted (`chmod 600`) and never commit it to git.

### Token Map (`TOKENS` inside `index.js`)

Each entry becomes a **sub‑command** after the prefix. Example:

```js
const TOKENS = {
  adas: {
    symbol: 'USDT',
    name: 'ADAS',
    contract: '0x55d398326f99059ff775485246999027b3197955', // USDT on BSC (lowercase ok; checksummed at runtime)
    decimals: 18,
    wallet: '0xe7d8921d7f67cf4280d18e5d0dc074813e527d1c',  // optional per-token wallet
    channels: ['1438127006695952485', '1418913151013093449'], // auto-post targets
    enableScheduler: true                                   // optional per-token override
  },

  dogegrid: {
    symbol: 'USDT',
    name: 'DogeGrid',
    contract: '0x55d398326f99059ff775485246999027b3197955',
    decimals: 18,
    wallet: '0x836D14b554399FEaDAFA3B30cAe49948880BA21b',
    channels: ['1431986501998219324'],
    enableScheduler: true
  },
};
```

**Notes**
- **Wallet selection**: uses `token.wallet` if set, otherwise `DEFAULT_WALLET_ADDRESS` from `.env`.
- **Per-token scheduler**: if `enableScheduler` is omitted, it **inherits** the global flag `ENABLE_SCHEDULER`.
- **Decimals** must match the token contract (USDT on BSC uses `18`).

---

## Commands (examples)

- `!bscscan help` — list available token commands and effective wallets  
- `!bscscan adas` — fetches the balance for token key `adas`  
- `!bscscan dogegrid` — fetches the balance for token key `dogegrid`

**What gets posted:**
```
💰 USDT (ADAS) Balance
• Network (chainid): 56
• Address: 0x...
• Contract: 0x...

➡️ 12345.6789 USDT
(_raw value_: "12345678900000000000000")
```

---

## Scheduling

- Uses `node-cron` with the expression `0 8,14,20 * * *` (server local time).  
- For each token with scheduling **enabled**:
  - Fetch balance, then **post** to every channel ID listed in that token’s `channels` array.
- Global toggle via `.env`:
  - `ENABLE_SCHEDULER=true|false`
- Per-token override:
  - `enableScheduler: true|false` inside the token entry.

> Make sure your server’s timezone is correct (e.g., `Europe/Paris`).

---

## Installation & Run

```bash
# 1) Install dependencies
npm install discord.js dotenv node-cron ethers

# 2) Create and fill .env (see above)

# 3) Run
node index.js
```

### Systemd (optional)

`/etc/systemd/system/bscscanadas.service`:
```ini
[Unit]
Description=Discord USDT Balance Bot
After=network-online.target

[Service]
Type=simple
WorkingDirectory=/opt/bscscanadas
ExecStart=/usr/bin/node /opt/bscscanadas/index.js
Restart=always
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now bscscanadas.service
sudo systemctl status bscscanadas.service
journalctl -u bscscanadas.service -f
```

---

## Permissions & Invite

- In the Discord Dev Portal, enable **Message Content Intent**.
- Invite with scopes `bot` and permissions sufficient to **read** and **send messages** in target channels.

> If you set per‑guild **nicknames** in code, also grant **Manage Nicknames** and place the bot role high enough.

---

## Error Handling & Troubleshooting

- **`Error [TokenInvalid]` on login**  
  Your `DISCORD_TOKEN` in `.env` is wrong or expired. Re‑copy/regenerate it.

- **`bad address checksum`**  
  The script normalizes addresses with `ethers.utils.getAddress(...)`. Ensure **addresses are valid** (40 hex chars + `0x`).

- **No message on `!bscscan <token>`**  
  - Verify the **prefix** matches `PREFIX` in `.env`.  
  - Ensure the **token key** exists in `TOKENS`.  
  - The bot must have **read/send** permissions in that channel.

- **Scheduler didn’t post**  
  - Confirm `ENABLE_SCHEDULER=true` and/or the token’s `enableScheduler` isn’t false.  
  - Check server time & timezone.  
  - Look at logs (`journalctl -u ...`).

- **RPC/network issues**  
  - Try another BSC RPC endpoint (e.g., public seed vs provider).  
  - Verify connectivity/firewall; consider retries/backoff for high‑traffic periods.

---

## Security Notes

- Keep the bot token in **`.env` only** and protect the file permissions.  
- Grant **minimal** Discord permissions (principle of least privilege).  
- If you manage nicknames, ensure the bot role is **above** members it needs to rename.

---

## Extending

- Add more tokens to `TOKENS` with their own **contracts**, **decimals**, **wallets**, and **channels**.  
- Add more schedule times by adjusting the **cron expression**.  
- Format balances with custom rules (e.g., fixed decimals, rounding).

---

**That’s it!** The script provides a clean, prefix‑command workflow and a scheduler to keep channels updated with wallet balances—fully via on‑chain RPC, without third‑party APIs.