# SolTail Radar — Long-Tail Solana Pool & Liquidity Scanner

**Track:** Analytics / Consumer Apps  
**Live Demo:** https://YOUR_USERNAME.github.io/soltail-radar/

## What It Does
SolTail Radar helps Solana traders discover newly launched DEX pools in real time while filtering out ultra-low-liquidity risks.

- **Live Solana Pool Feed:** Fetches newly created DEX pools on Solana using the CoinGecko Onchain API (`/onchain/networks/solana/new_pools`).
- **Liquidity Risk Badges:** Automatically flags pools as *Healthy Liquidity*, *Low Liquidity*, or *Micro / High Risk* based on USD pool reserves.
- **Solana Wallet Watchlist:** Connect a Phantom/Solana wallet to bookmark and save pools to a wallet-linked watchlist.
- **Client-Side Key Security:** Users enter their own CoinGecko API key locally in the browser (`localStorage`), keeping keys completely off GitHub.

## How to Run Locally
1. Clone this repository.
2. Open `index.html` in any modern web browser.
3. Paste your CoinGecko Demo or Analyst API key into the top bar and click **Save Key**.

---
*Data by Coingecko API*
