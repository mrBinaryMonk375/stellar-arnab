# Stellar Survey Builder dApp

Stellar Survey Builder is a Soroban-based survey dApp with a React + Vite frontend and a Rust smart contract.
It lets you connect Freighter, create surveys, submit responses, and inspect on-chain analytics.

## Features

- Landing page experience before entering the dashboard
- Wallet connection using Freighter (`@stellar/freighter-api`)
- Survey lifecycle actions:
	- Create survey
	- Submit response
	- Close survey
	- Fetch survey and list surveys
	- Get response counts and participation checks
- Soroban contract interaction through Stellar SDK

## Tech Stack

- Frontend: React 19 + Vite
- Smart Contract: Rust (Soroban)
- Blockchain: Stellar Soroban Testnet
- Wallet: Freighter

## Project Structure

```
.
├── contract/                 # Soroban smart contract workspace
│   └── contracts/hello-world # Contract source
├── lib/stellar.js            # Frontend contract call helpers
├── public/                   # Static assets/screenshots
├── src/                      # React app
└── README.md
```

## Getting Started

### 1) Install dependencies

```bash
npm install
```

### 2) Run development server

```bash
npm run dev
```

The app starts on a local Vite URL (for example `http://localhost:5173`).

### 3) Build for production

```bash
npm run build
```

## Wallet and Contract Setup

- Install and unlock Freighter wallet in your browser
- Use a Stellar Testnet account for transactions
- Contract configuration lives in `lib/stellar.js`:
	- `CONTRACT_ID`
	- `DEMO_ADDR`
	- Soroban RPC URL / network passphrase

## Screenshots

### Main App Dashboard

![Main App Dashboard](public/main_landing.jpeg)

### Landing Page

![Landing Page](public/landing_page.jpeg)

### Contract on Stellar Expert

![Wallet and Contract](public/wallet.jpeg)

## Notes

- This project currently targets **Stellar Testnet**.
- Make sure your wallet has sufficient test XLM before sending write transactions.
- Large JS bundle warnings from Vite can be optimized later via route/code splitting.
