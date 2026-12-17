# ExitAnt EdgeX — Fibo R-R bot for edgeX

Deploy this automated trading bot to **your own Render account** as a background
worker. The bot runs from a prebuilt Docker image; this repository contains **only
the Render Blueprint (`render.yaml`)** — no source code.

## Deploy to Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/ExitAnt-dev/exitant-edgex)

```
https://render.com/deploy?repo=https://github.com/ExitAnt-dev/exitant-edgex
```

1. Click the button (or open the link) and sign in to Render.
2. Render reads `render.yaml` and proposes **one background worker in Frankfurt** with a
   **1 GB persistent disk** mounted at `/data` (settings and positions survive restarts and redeploys).
3. Enter the environment variables listed below. They are marked `sync: false`, so Render asks you for
   them on the deploy screen and stores them **only in your own Render account**.
4. Click **Deploy Blueprint** and wait for the first deploy to finish.
5. Open Telegram and send **`/start`** to your bot to begin setup.

**Already running from the old Blueprint (`ExitAnt-dev/fibo-rr-edgex`)?** Keep your service and its disk as they are —
your settings and positions live on that disk. **Do not re-sync it with this Blueprint**: the disk here has a new name
(`exitant-edgex-state`), and a sync could attach a new, empty disk. To move to the new image, open your service in the
Render dashboard → **Settings → Image URL**, change it to `docker.io/exitant/exitant-edgex:latest`, and save (Render
redeploys with the same disk).

## Before you deploy

- **An edgeX account with USDC.** Connect your wallet at [edgex.exchange](https://pro.edgex.exchange) and deposit USDC.
- **An API key for Perps V2.** In edgeX, open **API Management → Perps V2**:
  - create an API key — you get the **API Key**, **Secret** and **Passphrase** (the secret is shown once: copy it then);
  - open **SDK Signer** — it shows your **Account ID** and the **Private Key (Signer Key)** the bot signs orders with.
    This is the L2 trading key of edgeX, **not** your wallet's private key or recovery phrase.
- **Symbols.** This build trades eight perpetuals: BTC, ETH, SOL, HYPE, BNB, ZEC, XAU (gold) and NVDA (stock).
  NVDA follows US market hours: while the market is closed edgeX takes no market orders, so the bot places an
  immediate-or-cancel limit order at the edge of the allowed price range instead, and skips the entry if it does not fill.
- **One position per symbol.** edgeX keeps one position per symbol (One-Way), so a symbol runs long **or** short. The
  Bidirectional position mode is shown as "Not Available" in the edgeX app and there is no API to switch it, so the
  bot offers no two-way option. Do not run two bots on the **same symbol** of one account.
- **Demo trading (optional).** On the first `/start` the bot asks whether to trade on your **live** account or on your
  edgeX **Demo Trading** account (demo funds; get them in the edgeX web under Demo Trading → Claim Demo Funds). The choice
  is saved and kept across restarts; choose again with "Start setup over" in the menu.

## Environment variables

| Variable | What to enter |
|---|---|
| `EDGEX_ACCOUNT_ID` | Your edgeX **Account ID** (digits only) — shown on the SDK Signer screen |
| `API_KEY` | The **API Key** of the Perps V2 key |
| `SECRET_KEY` | The **Secret** of the same key |
| `PASSPHRASE` | The **Passphrase** of the same key |
| `EDGEX_PRIVATE_KEY` | The **Private Key (Signer Key)** from SDK Signer — 64 hex characters, the `0x` prefix is optional |
| `TELEGRAM_BOT_TOKEN` | Bot token issued by [@BotFather](https://t.me/BotFather) |
| `TELEGRAM_CHAT_ID` | Your own Telegram chat ID — the bot ignores every other sender and every group |

Optional — only if your edgeX **Demo Trading** account uses its own values. Add them yourself under Render →
Environment; anything left out falls back to the live value above:

| Variable | What to enter |
|---|---|
| `EDGEX_DEMO_ACCOUNT_ID` | The demo account's ID (digits). Leave it out and the bot finds the demo account itself |
| `EDGEX_DEMO_API_KEY` · `EDGEX_DEMO_SECRET_KEY` · `EDGEX_DEMO_PASSPHRASE` | A Perps V2 API key created while the demo account is selected |
| `EDGEX_DEMO_PRIVATE_KEY` | The demo account's Private Key (Signer Key) from SDK Signer |

Nothing else to configure: the exchange, trading mode and state-file location are built into the image.

## What the bot does

Fibo R-R waits for a Bollinger Band breakout on the 5- or 15-minute chart, then enters in up to six steps
(levels) at the spacing you configure, takes profit per level at a Fibonacci ratio towards the opposite
band breakout, keeps one exchange stop-loss for the bot's own quantity at your loss limit, and resets the
ladder on an opposite breakout, after a time limit or by hand. A margin guard trims the position when used
margin exceeds your threshold. Every parameter is set in Telegram; twelve languages are supported.
Amounts are in USDC.

**Cash vault on edgeX:** moving money out of the trading account needs your wallet's signature, which the bot does not
have. The optional vault is therefore kept **in the bot's ledger only** — the stored share stays in your edgeX account
(and counts as margin). To set it apart for real, move it yourself in the edgeX web app.

## How it works

- **Prebuilt image.** The worker pulls `docker.io/exitant/exitant-edgex:latest` from Docker Hub. The image ships
  a compiled binary only — no Python source is included or exposed.
- **Background worker.** There is no web page; the bot runs continuously and talks to you through Telegram.
- **Your keys stay yours.** The keys are read from your own Render environment, are used only to authenticate requests
  and sign orders, and are never logged, stored or sent anywhere else. The bot cannot withdraw or transfer funds.
  The bot never asks for a key in Telegram — if you paste one into the chat, it deletes the message and warns you.
- **Persistent state.** Settings, positions and pending orders live in a small database on the `/data` disk.

## Important

- **Keep the instance count at 1.** Two instances cause a Telegram `getUpdates` conflict.
- Render **background workers have no free plan** — choose Starter or higher.
- **Live means real money.** Unless you choose Demo on the first screen, the bot trades your live account. Begin with a small allocation and watch one full cycle
  (breakout → entries → take-profit/stop-loss) on your account before scaling up.
- After the deploy succeeds, send **`/start`** in Telegram to configure the bot.
- **Never roll back to an edgeX image without demo support once anyone has chosen Demo.** Older images do not know
  the saved live/demo choice and would resume demo settings on the **live** account. If the saved choice cannot be read,
  the current image does not guess: it holds trading and asks you to choose the account again.

---

Blueprint spec: <https://render.com/docs/blueprint-spec> · Prebuilt images: <https://render.com/docs/deploying-an-image>
