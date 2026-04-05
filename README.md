# CEX-DEX Latency Arbitrage: L1 vs L2

**Arnav Pandit | Princeton University ORFE | Senior Thesis | Spring 2026**

Advisor: Professor Boris Hanin

---

## Overview

Empirical analysis of latency arbitrage between centralized exchanges (CEX) and Uniswap v3 pools on Ethereum mainnet (L1) and Arbitrum One (L2), February 19 – March 17, 2026. The central question: does a 48x block time reduction from L1 to L2 create a more efficient DEX, and can efficiency be measured in dollars?

---

## Notebooks

**Thesis_CEX_Fetch.ipynb** — Pulls 1-minute OHLCV candles from Binance US, KuCoin, Coinbase, and Bitstamp via CCXT for ETH and WBTC.

**Thesis_L1_Fetch.ipynb** — Fetches Uniswap v3 60-second TWAP prices from Ethereum mainnet using Alchemy RPC, with binary search block-to-timestamp mapping.

**Thesis_L2_Fetch.ipynb** — Same as above for Arbitrum One (L2), querying WETH/USDC.e and WBTC/USDC.e pools.

**Thesis_gas_fetch.ipynb** — Collects L1 and L2 base fee data from block headers, resampled to a 1-minute grid.

**Thesis_final_analysis.ipynb** — Full five-layer analysis: gap distribution, Kaplan-Meier survival, Monte Carlo backtest (N=1,000), venue viability matrix, and four robustness checks.

---

## Requirements
```bash
pip install pandas numpy matplotlib scipy lifelines ccxt web3 pyarrow
```
