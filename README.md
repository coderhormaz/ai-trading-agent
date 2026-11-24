# AI Trading Agent — ETHGlobal 2025

An AI trading agent built for ETHGlobal 2025. Instead of filling in swap forms, you type what you want in plain language — for example "swap 5 ETH for USDC" — and the agent prepares the trade on Uniswap V3 on Polygon for your confirmation.

## Live Demo

https://eth-global-2025-beige.vercel.app/

## Features

- Natural-language swap commands through a chat interface, e.g. "swap 5 ETH for USDC"
- Swaps executed on Uniswap V3 on Polygon (chain ID 137)
- Supported tokens: ETH, WETH, USDC, USDT, MATIC, DAI and WBTC on Polygon
- Wallet generation and wallet import
- Every trade is shown for confirmation before execution — nothing runs automatically
- 0.5% slippage setting
- Polygonscan links for transactions so you can verify them on-chain

## Tech Stack

- Vite + React + TypeScript
- Gemini AI for understanding natural-language commands
- Supabase
- Uniswap V3 on Polygon

## Getting Started

```bash
npm install
npm run dev
```

Environment variables are required. Copy `.env.example` to `.env` and fill in your own values:

```bash
cp .env.example .env
```

## Notes

> **Security warning — demo / development only.** Per this project's own documentation, wallet private keys are stored in browser localStorage unencrypted. Never use this with a wallet that holds real funds, and never import a wallet you care about. Use a throwaway wallet with test amounts only.

This repository is a fork developed during ETHGlobal 2025.
