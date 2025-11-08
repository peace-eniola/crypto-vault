# CryptoVault DeFi Lending Protocol — Refactored Edition

**Production-ready trustless lending infrastructure for the Stacks blockchain**, built with Clarity smart contracts.
CryptoVault enables **secure, overcollateralized, and trust-minimized DeFi lending** using SIP-010 compliant fungible tokens, featuring **real-time liquidation logic**, **partial repayments**, **price oracle integration**, and **robust safety mechanisms**.

---

## 🧩 System Overview

CryptoVault is a **fully on-chain DeFi lending protocol** that allows users to:

* **Deposit collateral tokens** to borrow other fungible tokens.
* **Accrue interest** over time on borrowed assets.
* **Repay loans partially or fully** with interest.
* **Liquidate risky positions** automatically when collateral ratios fall below thresholds.
* **Administer protocol parameters** safely through controlled, owner-only functions.

The system is designed to ensure **financial soundness**, **trustless execution**, and **resilience against oracle manipulation** and **overflow errors** through **safe-math utilities** and strict validation layers.

---

## 🏗️ Contract Architecture

### Core Contract: `CryptoVault.clar`

| Component                   | Description                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------- |
| **Protocol Initialization** | Controlled setup of system parameters, whitelisted assets, and price feeds.           |
| **Collateral Management**   | Secure SIP-010 token transfers to and from the protocol contract wallet.              |
| **Loan Lifecycle**          | Full loan process including creation, interest accrual, repayment, and liquidation.   |
| **Liquidation Engine**      | Incentivized liquidation when the collateral ratio drops below the threshold.         |
| **Admin Controls**          | Contract owner functions for pausing, updating thresholds, and price feeds.           |
| **Safety Utilities**        | Safe-math, overflow checks, price freshness validation, and paused state enforcement. |

---

### 🔐 Key Traits and Interfaces

* **SIP-010 Fungible Token Standard**

  * Imported via `ft-trait` for all token operations.
  * Guarantees compatibility with all SIP-010-compliant assets.

---

### ⚙️ Data Structures

| Data Structure       | Purpose                                                                                   |
| -------------------- | ----------------------------------------------------------------------------------------- |
| `loans`              | Tracks each loan’s metadata (borrower, amounts, interest rate, status, etc.).             |
| `user-loans`         | Maintains a list of active loan IDs for each user.                                        |
| `collateral-prices`  | Stores the latest price and block height for each whitelisted token.                      |
| `whitelisted-tokens` | Controls which tokens are approved for collateral or loans.                               |
| Global `data-vars`   | Maintain protocol-wide stats (collateral locked, loans issued, liquidation volume, etc.). |

---

## 🔄 Loan Lifecycle Overview

1. **Deposit Collateral**

   * User deposits SIP-010 tokens as collateral.
   * Tokens are transferred into the protocol wallet (`PROTOCOL-WALLET`).

2. **Request Loan**

   * User requests a loan against deposited collateral.
   * Protocol checks collateral ratio using latest oracle price.
   * If collateralization > minimum ratio, the loan is approved.

3. **Interest Accrual**

   * Interest is calculated per block using a time-weighted formula.
   * Updated during repayment, liquidation, or debt queries.

4. **Repayment**

   * Borrower can repay fully or partially at any time.
   * Full repayment unlocks collateral; partial reduces outstanding debt.

5. **Liquidation**

   * If collateral ratio ≤ liquidation threshold:

     * Any actor can liquidate the loan.
     * Liquidator repays the debt and receives the collateral + liquidation bonus.

---

## 🔒 Safety & Validation Layers

* **Safe Math** — Prevents overflows in addition, multiplication, and division.
* **Access Control** — Owner-only administrative functions with strict assertions.
* **Paused State** — Emergency halt for all protocol operations.
* **Oracle Freshness Check** — Ensures prices are updated within a valid block window (`MAX-PRICE-AGE`).
* **Price Validation** — Rejects unrealistic or zero values for oracle inputs.
* **Loan State Integrity** — Prevents interactions with invalid, inactive, or liquidated loans.

---

## 📊 Protocol Parameters

| Parameter                  | Description                             | Default                  |
| -------------------------- | --------------------------------------- | ------------------------ |
| `minimum-collateral-ratio` | Required ratio for new loans            | `150%`                   |
| `liquidation-threshold`    | Collateral ratio triggering liquidation | `125%`                   |
| `platform-fee-rate`        | Fee charged by protocol                 | `1%`                     |
| `LIQUIDATION-BONUS`        | Bonus given to liquidators              | `10%`                    |
| `MAX-INTEREST-RATE`        | Maximum allowed rate per year           | `50%`                    |
| `MAX-PRICE-AGE`            | Maximum block age of price data         | `1440` blocks (~10 days) |

---

## 🧠 Core Read-Only Views

| Function               | Description                                                         |
| ---------------------- | ------------------------------------------------------------------- |
| `get-loan-details`     | Returns metadata of a specific loan.                                |
| `get-current-debt`     | Returns principal, interest, and total debt for a loan.             |
| `get-loan-health`      | Returns collateral ratio, liquidation threshold, and health status. |
| `get-user-loans`       | Lists all active loans of a user.                                   |
| `get-platform-stats`   | Returns aggregate protocol metrics.                                 |
| `get-token-price`      | Returns the current oracle price of a token.                        |
| `is-token-whitelisted` | Checks whether a token is approved for lending.                     |

---

## ⚡ Data Flow Overview (High-Level)

```
 ┌───────────────────┐
 │ User Wallet       │
 └───────┬───────────┘
         │ deposit-collateral
         ▼
 ┌───────────────────┐
 │ CryptoVault       │
 │ (Smart Contract)  │
 ├───────────────────┤
 │ Validate Inputs   │
 │ Lock Collateral   │
 │ Record Loan       │
 │ Track Interest    │
 └───────┬───────────┘
         │
         ▼
 ┌───────────────────┐
 │ Token Contracts   │
 │ (SIP-010 Assets)  │
 └───────────────────┘
```

---

## 🧰 Developer Notes

* **Smart Contract Language:** Clarity (Stacks Blockchain)
* **Trait Dependency:** `sip-010-trait` for fungible token standard.
* **Deploying:** Requires proper contract deployment order (traits first, then protocol).
* **Testing:** Validate all public functions under paused and unpaused conditions.
* **Oracle Updates:** Should be automated or governed through a secure off-chain process.

---

## 🚀 Future Enhancements

* Integrate decentralized oracle feed (e.g., Chainlink on Stacks).
* Add dynamic interest rate model.
* Support NFT collateralization.
* Implement governance-controlled parameters and DAO integration.

---

## 🧾 License

**MIT License** — Free to use, modify, and distribute with proper attribution.
Designed and maintained by senior Clarity engineers for secure, composable DeFi systems on Stacks.
