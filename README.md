# ☕ Buy Me a Coffee — Stellar dApp

A creator-focused tip page where supporters can send XLM to a creator on the **Stellar Testnet** using the **Freighter** wallet. Attach a personal message via the transaction Memo field — all settled on-chain in one click.

Built for **Level 1 — White Belt** of Stellar Journey to Mastery.

![network](https://img.shields.io/badge/network-Stellar%20Testnet-4F9DFF)
![wallet](https://img.shields.io/badge/wallet-Freighter-E8A838)
![stack](https://img.shields.io/badge/stack-React%20%2B%20Vite-61DAFB)

---

## ✨ What it does

- **Connect** to the Freighter wallet (Stellar Testnet only)
- **Displays** the connected wallet's truncated public key and live XLM balance
- **Preset tip options**:
  - ☕ 1 Coffee = **2 XLM**
  - ☕☕☕ 3 Coffees = **6 XLM**
  - ☕☕☕☕☕ 5 Coffees = **10 XLM**
  - Custom XLM amount input
- **Optional message** (attached to the transaction as `Memo.text`)
- **Dynamic fee** fetched via `server.fetchBaseFee()` at transaction build time
- **Real-time feedback**: loading spinner, Freighter approval stage, success banner, error banner
- **Transaction hash** shown as a clickable link to [Stellar Expert](https://testnet.stellar.expert/)
- **Friendbot** one-click funding for brand-new testnet accounts

---

## 🧱 Tech Stack

| Layer | Tool |
|-------|------|
| Framework | [React 18](https://react.dev/) + [Vite 5](https://vitejs.dev/) |
| Styling | [Tailwind CSS 3](https://tailwindcss.com/) |
| Stellar SDK | [`@stellar/stellar-sdk`](https://www.npmjs.com/package/@stellar/stellar-sdk) v13 |
| Wallet API | [`@stellar/freighter-api`](https://www.npmjs.com/package/@stellar/freighter-api) v5 |
| Network | Stellar Testnet · Horizon `https://horizon-testnet.stellar.org` |

---

## 🚀 Local Setup

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- [Freighter wallet](https://www.freighter.app/) browser extension installed
- Freighter switched to **Testnet** (extension → network switcher → **Testnet**)

### 1. Clone & Install

```bash
git clone https://github.com/<your-username>/stellar-tip-splitter.git
cd stellar-tip-splitter/stellar-tip-splitter
npm install
```

### 2. Configure the Creator Address

Open `src/config.js` and replace the `CREATOR_ADDRESS` constant with **your own Stellar Testnet public key**:

```js
// src/config.js
export const CREATOR_ADDRESS = 'G...'  // ← Your Testnet public key here
```

You can also update `CREATOR_NAME` and `CREATOR_BIO` in the same file.

### 3. Run the Dev Server

```bash
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

### 4. Fund Your Testnet Wallet

If your Freighter testnet account has 0 XLM, click **"Fund via Friendbot"** after connecting — the app requests free testnet XLM automatically. You can also fund manually at the [Stellar Laboratory](https://laboratory.stellar.org/#account-creator?network=test).

### 5. Send a Coffee

1. Click **Connect Freighter Wallet** and approve.
2. Select a preset tip (1 / 3 / 5 coffees) or type a custom XLM amount.
3. Optionally type a message in the memo field.
4. Click **☕ Send XLM** — Freighter popup appears.
5. Approve → success banner shows the transaction hash with a Stellar Expert link.

---

## 📂 Project Structure

```
src/
  config.js                  # CREATOR_ADDRESS, TIP_OPTIONS, network constants
  lib/
    stellar.js               # All wallet + Horizon/Stellar SDK logic
  components/
    WalletPanel.jsx          # Connect / disconnect / balance header
    CreatorHeader.jsx        # Creator avatar, name, bio
    CoffeeCard.jsx           # Preset selector, custom input, memo, send button
    TxResult.jsx             # Success / error / pending transaction feedback
  App.jsx                    # Wires all state and components together
  index.css                  # Global styles + Tailwind directives
```

---

## ⚠️ Notes

- This app runs **exclusively on Stellar Testnet**. No real funds are involved.
- Freighter has no programmatic disconnect API — disconnecting clears local state only. Revoke site access from inside the Freighter extension's connected-sites settings.
- `Memo.text` supports a maximum of **28 bytes** on Stellar. The app enforces this with a character counter.

## 📄 License

MIT
