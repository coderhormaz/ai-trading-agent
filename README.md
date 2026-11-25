# AI Trading Agent

AI Trading Agent is a web app where you type a token swap in plain English, such as "swap 5 ETH for USDC", and a chat agent turns it into a quote on Polygon that you confirm or cancel. It was built for the ETHGlobal 2025 hackathon with React, TypeScript, Google Gemini, ethers and Supabase.

**Live demo:** https://eth-global-2025-beige.vercel.app

> **Status:** hackathon prototype. Swaps are simulated from start to finish. No trade is sent to the blockchain, and the transaction hash shown after you confirm is a random placeholder.

## Features

- **Plain-English swap commands.** Google Gemini extracts the two tokens and the amount from your message. If the Gemini call fails, a regular-expression parser takes over.
- **Quote and confirm flow.** The agent shows the amount, estimated output and route, then waits for you to type "yes" or "no".
- **Simulated execution.** After "yes", the chat walks through signing, broadcasting and confirmation as a demo. Balances do not change.
- **Account and wallet creation.** Sign up with email and password through Supabase Auth. The app generates an Ethereum-compatible wallet in the browser, encrypts the private key with AES and stores the encrypted key in Supabase.
- **Wallet page.** POL balance, a QR code for receiving funds, recent transactions, and private key reveal after you enter your password.
- **Token page.** Reads POL, USDC, USDT and WETH balances on Polygon mainnet and values them with CoinGecko prices.

Tokens the chat agent recognises: POL, WPOL, USDC, USDT, WETH, WBTC, DAI and LINK. MATIC and WMATIC are treated as POL and WPOL.

## How it works

```mermaid
flowchart LR
  A[Chat message] --> B[Gemini parser]
  B -->|call fails| C[Regex parser]
  B --> D[Quote service]
  C --> D
  D --> E{Type yes or no}
  E -->|yes| F[Simulated swap steps]
  E -->|no| G[Cancelled]
```

1. `src/lib/gemini.ts` turns the message into a structured swap: from token, to token and amount.
2. `src/lib/uniswapV4.ts` tries a Uniswap V4 quoter first. Its contract addresses are placeholders, so every quote comes from a fixed table of exchange rates in the code.
3. `src/components/AIAgent/AIAgentChat.tsx` shows the quote and plays the simulated execution once you confirm.

`src/lib/uniswap.ts` contains a separate Uniswap V3 `exactInputSingle` swap for Polygon. Only its balance reader is used by the interface today. The swap function is not connected to the chat.

## Tech stack

| Area | Used |
| --- | --- |
| Frontend | React 19, TypeScript 5.8, Vite 7 |
| Styling and motion | Tailwind CSS 3, Framer Motion 12, Lucide icons |
| AI | Google Gemini through `@google/generative-ai` (`gemini-1.5-flash`) |
| Blockchain | ethers 6, Polygon mainnet (chain ID 137) |
| Accounts and database | Supabase Auth and Postgres with row-level security |
| Key encryption | crypto-js (AES) |
| Market prices | CoinGecko API |

## Getting started

You need Node.js 20.19 or newer (or 22.12 or newer) and a Supabase project.

```bash
git clone https://github.com/coderhormaz/ai-trading-agent.git
cd ai-trading-agent
npm install
```

Run `supabase_schema.sql` in the Supabase SQL editor to create the `user_wallets` and `transactions` tables. Turn off email confirmation in Supabase Auth, because sign-up saves the new wallet straight away and needs an active session to do it.

Create a `.env` file in the project root:

| Variable | Purpose | Required |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | Supabase project URL | Yes |
| `VITE_SUPABASE_ANON_KEY` | Supabase anonymous (public) key | Yes |
| `VITE_ENCRYPTION_KEY` | Combined with the user's password to encrypt wallet keys. Use a long random value and do not change it later, or existing wallets cannot be unlocked | Yes |
| `VITE_POLYGONSCAN_API_KEY` | Transaction history lookup | No |

```bash
npm run dev
```

Other scripts: `npm run build`, `npm run preview` and `npm run lint`.

## Project structure

```text
src/
  components/AIAgent/     chat agent, wallet unlock and agent sidebar
  components/dashboard/   token and wallet pages
  components/             landing page sections and sign-in modal
  contexts/               Supabase session and wallet state
  lib/                    Gemini, Uniswap, Polygon, price and wallet helpers
supabase_schema.sql       database tables and row-level security policies
```

## Limitations

- Swaps are simulated and quotes use fixed rates, not live market prices.
- The landing page chat demo, network balances and prices are scripted sample content. The app itself only connects to Polygon.
- The public RPC address in the code, `https://polygon-rpc.com`, now refuses anonymous requests, so balances show as zero until it is replaced.
- Transaction history uses the old Polygonscan V1 API, which has been replaced by Etherscan API V2.
- There is no send form and no wallet import screen.
- The landing page contact form does not send messages.
- The deployed site has no single-page-app rewrite, so opening `/dashboard` directly returns a 404. Open the home page instead and a signed-in user is taken to the dashboard.
- This is a hackathon prototype that has not been audited. Do not send real funds to wallets it creates.
- No licence has been added yet.

## Possible improvements

- Connect the chat confirmation to the Uniswap V3 swap in `src/lib/uniswap.ts`, starting on a testnet.
- Replace the fixed rate table with on-chain quotes from a Uniswap quoter contract.
- Make the RPC address an environment variable and move transaction history to Etherscan API V2.
- Move to a current Gemini model.
- Add a `vercel.json` rewrite so `/dashboard` works on refresh.
- Remove unused packages such as `web3`, `three` and `@web3-react/core`, and the empty placeholder files.

## Author

Built by [Hormaz Daruwala](https://hormazdaruwala.com) ([@coderhormaz](https://github.com/coderhormaz)) with [@coderrazzaq](https://github.com/coderrazzaq) for ETHGlobal 2025.
