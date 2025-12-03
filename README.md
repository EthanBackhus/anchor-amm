# Anchor AMM

A clean, minimal Automated Market Maker (AMM) written in **Solana + Anchor**, implementing a classic **constant-product liquidity pool** (`x * y = k`).  
This repository demonstrates the core logic behind AMMs in the simplest possible form — perfect for learning, auditing, or extending into more advanced DeFi primitives.

---

## ✨ Features

### 🧱 **AMM Core**
- Two-token constant-product liquidity pool (Uniswap-style)
- PDA-owned vault token accounts
- LP token minting & burning
- Invariant-based pricing and slippage protection

### 🔄 **Instructions Included**
The program implements **exactly four** instructions:

#### **1. Initialize**
- Creates the AMM config account
- Creates LP mint PDA
- Creates vault token accounts for X and Y
- Stores invariant parameters & fee bps

#### **2. Deposit**
- User deposits token X and token Y
- LP tokens are minted based on proportional contribution
- Supports:
  - max_x / max_y slippage guards
  - initial deposit (bootstrap)
  - proportional deposits using `xy_from_l` math

#### **3. Withdraw**
- User burns LP tokens
- Withdraws proportional amounts of X and Y
- Supports:
  - min_x / min_y slippage constraints
  - proportional reserve calculation

#### **4. Swap**
- Swap X → Y or Y → X
- Constant product invariant enforced
- Fee deducted from the input
- Slippage protected (`min` output)
- Vault → user transfer via PDA signer

---

## 📐 How It Works

The AMM uses the `constant_product_curve` crate for invariant math (same math used in large Solana DEXes):

- `xy_deposit_amounts_from_l` – calculates balanced deposit amounts  
- `swap` – computes input, output, fees  
- `xy_withdraw_amounts_from_l` – computes proportional withdrawals  

Vaults for X and Y are
