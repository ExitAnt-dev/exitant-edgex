# ExitAnt EdgeX

Deploy this automated trading bot to **your own Render account** as a background worker. The bot runs from a prebuilt Docker image;
this repository contains **only the Render Blueprint (`render.yaml`)** — no source code.

**ExitAnt EdgeX** runs three strategies in one bot on one account, with the rules of the TanQuant backtest engine on the exchange's
own candles (daily, 4-hour or 1-hour — chosen in the bot):

- 🐢📈 **Larry Turtle** — the Turtle + Larry Connors RSI2 merge (also Turtle only or Connors only)
- 📐 **R-R** — the Fibonacci ladder of TanQuant's “R-R + Larry Turtle (combo)” screen (long)
- 🧩 **DCA** — the split buying of TanQuant's “Larry Turtle DCA (merge)” screen (long)

Run any one alone, any two, or all three on the same account. In the bot choose **🧩 Pick strategies (Larry Turtle · R-R · DCA)**, or copy a
TanQuant result with **“Copy bot setup”** from the combo or merge screen, paste it into the bot, and switch strategies on or off later under
**🔧 Change Settings → 🧩 Strategies on/off** (to run R-R or DCA without Larry Turtle, switch Larry Turtle off there). The shares of the account are
set in the same place: with Larry Turtle on, R-R and DCA each take 10–90% and Larry Turtle the rest; with it off, R-R and DCA split 100%.
Setup texts of the standalone Fibo R-R or USA DCA bots use different rules (stop loss, spacing, splits), so the bot refuses them with the reason and
what to paste instead — it never trades a different strategy than the one you backtested.

## Deploy to Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/ExitAnt-dev/exitant-edgex)

```
https://render.com/deploy?repo=https://github.com/ExitAnt-dev/exitant-edgex
```

1. Click the button (or open the link) and sign in to Render.
2. Render reads `render.yaml` and proposes **one background worker in Frankfurt** with a **1 GB persistent disk** mounted at `/data`
   (settings, books, positions and the live/demo choice survive restarts and redeploys).
3. Enter the environment variables listed below. They are marked `sync: false`, so Render asks you for them on the deploy screen and stores them
   **only in your own Render account**.
4. Click **Deploy Blueprint** and wait for the first deploy to finish.
5. Open Telegram and send **`/start`** to your bot to begin setup.

## Coming from the previous ExitAnt EdgeX (Fibo R-R) image

This image replaces the Fibo-R-R-only image of the same name on the same Render service (`exitant-edgex`, disk `exitant-edgex-state` at
`/data`) — redeploy the existing service and keep the disk. On the first start the bot finds the previous bot's state file
(`/data/fibo-rr-edgex-state.db`) and **only reads it**: the file is never changed or deleted, so you can go back to the previous image.

- The language, the live/demo choice and a live account found earlier are kept.
- The previous R-R lines are **not carried over**: the standalone Fibo R-R rules (stop loss, spacing, guard steps, limit entries) differ
  from this bot's 📐 R-R (TanQuant's combo rules), so carrying them over would trade differently from what you set.
- The previous bot's positions and orders are left on the exchange untouched. The bot does not enter a symbol while the previous bot's
  orders or a quantity it did not open remain there.
- You get one Telegram message in your language with the previous lines, the symbols that still hold positions or orders, and how to continue:
  close those positions and cancel the leftover orders in the edgeX app, then paste the setup text from TanQuant's “R-R + Larry Turtle
  (combo)” screen (switch Larry Turtle off under 🔧 Change Settings → 🧩 Strategies on/off to run R-R only), or set up again with `/start`.

## Before you deploy

- **An edgeX account with USDC.** Connect your wallet at [edgex.exchange](https://pro.edgex.exchange) and deposit USDC. Deposited USDC is collateral
  right away — there is no spot-to-futures transfer.
- **API access needs staked EDGE.** edgeX unlocks API keys only after you stake at least **1,000 EDGE** from your Spot account
  ([edgex-api](https://pro.edgex.exchange/edgex-api): Stake → Create API Key). Until then **Details** shows nothing.
- **An API key (SDK Signer).** In edgeX, open **API Management → Perps**. The table shows, per account:
  - **Account ID** — the account number (`EDGEX_ACCOUNT_ID`, optional — leave it empty and the bot finds the account with the API key;
    if the key sees several live accounts, the bot asks you in Telegram which one to trade and remembers the choice);
  - **Trading Key → View** — the 64-hex key the bot signs orders with (`EDGEX_PRIVATE_KEY`). The `0x…` address shown in that column is **not**
    the key (the bot refuses it with a pointed message), and neither is your wallet's private key or recovery phrase;
  - **SDK Signer → Details** — the **API Key**, **Secret** and **Passphrase** (the secret is shown once: copy it then). The bot checks that the
    Trading Key is registered on the chosen account before it trades.
- **Symbols.** This build trades eight perpetuals: BTC, ETH, SOL, HYPE, BNB, ZEC, XAU (gold) and NVDA (stock).
  NVDA follows US market hours: while the market is closed edgeX takes no market orders, so the bot places an immediate-or-cancel limit order at
  the edge of the allowed price range instead, and skips the entry for that candle if it does not fill (a close is retried).
- **One position per symbol** — see *One position per symbol* below.
- **Live or demo.** On the first `/start` the bot asks, right after the language, whether to trade on your **live** account or on your edgeX
  **Demo Trading** account (demo funds; get them in the edgeX web under Demo Trading → Claim Demo Funds). The choice is saved and kept across
  restarts; choose again with “🆕 Start over” in the menu. Every restart notice and the main menu show which account is running.

## Environment variables

| Variable | What to enter |
|---|---|
| `API_KEY` | The **API Key** from SDK Signer → **Details** (API Management → Perps) |
| `SECRET_KEY` | The **Secret** of the same SDK Signer |
| `PASSPHRASE` | The **Passphrase** of the same SDK Signer |
| `EDGEX_PRIVATE_KEY` | The key from **Trading Key → View** — 64 hex characters (the `0x` prefix is optional), not the `0x…` address shown in that column |
| `TELEGRAM_BOT_TOKEN` | Bot token issued by [@BotFather](https://t.me/BotFather) |
| `TELEGRAM_CHAT_ID` | Your own Telegram chat ID — the bot ignores every other sender and every group |

Optional — add them yourself under Render → Environment only if you need them:

| Variable | What to enter |
|---|---|
| `EDGEX_ACCOUNT_ID` | The **Account ID** (digits) of the account to trade. Leave it out and the bot finds it with the API key (several accounts → it asks in Telegram) |
| `EDGEX_DEMO_ACCOUNT_ID` | The demo account's ID (digits). Leave it out and the bot finds the demo account itself |
| `EDGEX_DEMO_API_KEY` · `EDGEX_DEMO_SECRET_KEY` · `EDGEX_DEMO_PASSPHRASE` | An SDK Signer created while the demo account is selected — only if the demo account uses its own values |
| `EDGEX_DEMO_PRIVATE_KEY` | The demo account's Trading Key (View) |

Nothing else to configure: the exchange, trading mode and state-file location are built into the image.

## One position per symbol

edgeX keeps **one position per symbol** on an account (one-way). All strategies of this bot trade that one account — exchange
sub-accounts are not used — so the bot makes sure two strategies or two directions never fight over one position:

- R-R and DCA buy **long only**. A symbol runs long *or* short: the “Both” direction is not offered, and the Turtle + Connors merge is long only.
  R-R and DCA can be added only while every Larry Turtle line runs long — the bot says why otherwise.
- A setting that would open the opposite side of a position the bot holds — in the wizard, in a pasted setup text or under 🔧 Change Settings — is
  refused with the reason and what you can do instead (keep the direction, change it after the position closes, or remove the symbol with
  “➖ Remove symbol” — the bot lets go and the position stays on the exchange).
- While trading, an entry is skipped (and you are told once) whenever the same symbol holds the opposite side, in the bot's books or on the exchange.
- Strategies on the same symbol and side share that one exchange position. The bot keeps each strategy's quantity in its own books and closes only
  that quantity; after a restart it reconciles the books with the exchange position. A quantity it did not open is left alone and reported, and
  Connors entries wait until it is gone.
- **Do not trade the same symbol by hand or with another bot on this account** — the exchange would merge it into the bot's position.

## Important

- **Keep the instance count at 1.** Two instances cause a Telegram `getUpdates` conflict.
- Render **background workers have no free plan** — choose Starter or higher.
- **Live means real money.** Unless you choose Demo on the first screen, the bot trades your live account. Begin with a small allocation.
- If the saved live/demo choice cannot be read after a restart, the bot does not guess: it sends no request to either account, keeps the settings
  and positions as they are, and asks you in Telegram which account to continue on.
- **A restart continues by itself.** With saved settings the bot resumes trading after every restart or redeploy without asking; to stop it,
  suspend the service in Render.

⚠️ Futures trading carries a very high risk of loss. Backtest results do not guarantee future returns.

---

Blueprint spec: <https://render.com/docs/blueprint-spec> · Prebuilt images: <https://render.com/docs/deploying-an-image>
