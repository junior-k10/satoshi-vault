# 🏦 **SatoshiVault Protocol**

### *Unlock Bitcoin’s Dormant Value Through Decentralized Collateralized Lending*

---

## **Overview**

**SatoshiVault** is a decentralized lending protocol built on the **Stacks blockchain**, designed to enable Bitcoin holders to unlock liquidity without selling their BTC.
By leveraging **trust-minimized smart contracts**, users can **deposit Bitcoin as collateral**, **borrow stablecoins**, and **retain full asset ownership** until loan repayment.

This protocol provides a transparent, overcollateralized lending framework that maintains user sovereignty, protects collateral through automatic liquidation triggers, and ensures system solvency with auditable on-chain data.

---

## **System Overview**

| Component                    | Description                                                                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Bitcoin Collateral Layer** | Users deposit BTC as collateral (via Stacks' PoX or wrapped BTC). The contract tracks BTC-equivalent value via oracle feeds. |
| **Lending Core**             | Handles loan requests, interest accrual, repayments, and liquidation based on collateralization ratios.                      |
| **Oracle Feed**              | Provides trusted asset price updates (BTC/USD or BTC/STX), essential for determining collateral ratios.                      |
| **Administrative Controls**  | Platform owner can initialize the protocol, adjust parameters (ratios, fees), and update oracle prices.                      |

### **Core Principles**

* **Non-custodial**: Users always maintain control of their BTC until liquidation or repayment.
* **Transparent Risk Management**: Loan health is enforced via on-chain collateral ratios.
* **Composable Architecture**: Can integrate with DeFi apps, DEXs, and vault strategies.

---

## **Contract Architecture**

```
SatoshiVault.clar
├── CONSTANTS & ERROR CODES
│   ├── Protocol ownership and valid asset registry
│   ├── Structured error handling (authorization, validation, loans, prices)
│
├── DATA STORAGE
│   ├── Global variables (platform state, ratios, totals)
│   ├── Loan registry (loan metadata by ID)
│   ├── User loan index (active loan references)
│   ├── Oracle price map (per-asset feed)
│
├── PRIVATE HELPERS
│   ├── Interest & collateral ratio calculators
│   ├── Liquidation checks
│   ├── Validation utilities (loan IDs, asset validity)
│
├── READ-ONLY FUNCTIONS
│   ├── get-loan-details
│   ├── get-user-loans
│   ├── get-platform-stats
│   ├── get-valid-assets
│
├── ADMIN FUNCTIONS
│   ├── initialize-platform
│   ├── update-collateral-ratio
│   ├── update-liquidation-threshold
│   ├── update-price-feed
│
└── CORE OPERATIONS
    ├── deposit-collateral
    ├── request-loan
    ├── repay-loan
```

---

## **Data Model**

### 🧩 **Global Variables**

| Variable                   | Type   | Description                                 |
| -------------------------- | ------ | ------------------------------------------- |
| `platform-initialized`     | `bool` | Tracks initialization state                 |
| `minimum-collateral-ratio` | `uint` | Required ratio for safe loan issuance       |
| `liquidation-threshold`    | `uint` | Ratio at which liquidation is triggered     |
| `platform-fee-rate`        | `uint` | Fee rate applied to borrowing               |
| `total-btc-locked`         | `uint` | Aggregate collateral locked in the protocol |
| `total-loans-issued`       | `uint` | Total loans ever created                    |

---

### 🧾 **Loan Registry (`loans`)**

| Field                | Type                | Description                                        |
| -------------------- | ------------------- | -------------------------------------------------- |
| `loan-id`            | `uint`              | Unique identifier for each loan                    |
| `borrower`           | `principal`         | User principal associated with loan                |
| `collateral-amount`  | `uint`              | Amount of BTC collateral locked                    |
| `loan-amount`        | `uint`              | Amount of stablecoin borrowed                      |
| `interest-rate`      | `uint`              | Fixed interest rate applied                        |
| `start-height`       | `uint`              | Block height when loan was initiated               |
| `last-interest-calc` | `uint`              | Last block height when interest was computed       |
| `status`             | `(string-ascii 20)` | Loan state: `"active"`, `"repaid"`, `"liquidated"` |

---

### 👤 **User Loan Index (`user-loans`)**

| Field          | Type             | Description                               |
| -------------- | ---------------- | ----------------------------------------- |
| `user`         | `principal`      | User address                              |
| `active-loans` | `(list 10 uint)` | List of active loan IDs owned by the user |

---

### 💹 **Collateral Price Feeds (`collateral-prices`)**

| Field   | Type               | Description                 |
| ------- | ------------------ | --------------------------- |
| `asset` | `(string-ascii 3)` | Asset ticker (e.g., "BTC")  |
| `price` | `uint`             | Oracle-provided asset price |

---

## **Core Functional Flows**

### 🪙 **1. Deposit Collateral**

Users deposit BTC to initialize their collateral position.

* Verifies platform initialization and amount validity
* Updates `total-btc-locked`

```clarity
(contract-call? .satoshi-vault deposit-collateral u500000)
```

---

### 💰 **2. Request Loan**

Borrower locks BTC as collateral and borrows stablecoins against it.

* Checks BTC price feed
* Ensures collateral ratio ≥ minimum threshold
* Creates new loan record
* Increments total loans counter

```clarity
(contract-call? .satoshi-vault request-loan u100000 u40000)
```

---

### 🔁 **3. Repay Loan**

User repays principal + interest to close loan.

* Computes accrued interest via block height difference
* Marks loan as `"repaid"`
* Releases collateral and updates user index

```clarity
(contract-call? .satoshi-vault repay-loan u1 u42000)
```

---

### ⚠️ **4. Liquidation Logic**

Automatically triggered when collateral ratio ≤ liquidation threshold.

* Calculates live ratio using BTC oracle price
* Executes `liquidate-position` to reclaim collateral and mark loan

---

## **Administrative Functions**

| Function                       | Description                     |
| ------------------------------ | ------------------------------- |
| `initialize-platform`          | One-time setup of protocol      |
| `update-collateral-ratio`      | Adjust minimum collateral ratio |
| `update-liquidation-threshold` | Tune liquidation safety margin  |
| `update-price-feed`            | Refresh BTC/STX price feeds     |

---

## **Error Codes**

| Code   | Meaning                     |
| ------ | --------------------------- |
| `u100` | Not authorized              |
| `u101` | Insufficient collateral     |
| `u102` | Below minimum threshold     |
| `u103` | Invalid amount              |
| `u104` | Already initialized         |
| `u105` | Not initialized             |
| `u106` | Invalid liquidation trigger |
| `u107` | Loan not found              |
| `u108` | Loan not active             |
| `u109` | Invalid loan ID             |
| `u110` | Invalid price               |
| `u111` | Invalid asset               |

---

## **Security Considerations**

* **Overcollateralization:** Ensures all loans maintain a safe LTV ratio.
* **Oracle Trust Assumptions:** Admin-controlled oracle must be cryptographically verified in production.
* **Access Control:** Only the `CONTRACT-OWNER` can modify system parameters.
* **Graceful Liquidation:** Liquidations protect solvency without penalizing users unfairly.

---

## **Future Enhancements**

* **Dynamic Interest Models**: Variable rates based on utilization.
* **Multi-Asset Collateralization**: Support for STX, sBTC, and wrapped BTC assets.
* **DAO Governance**: Transition administrative authority to a decentralized governance contract.
* **Automated Oracle Integration**: Chainlink or trust-minimized STX-based oracle network.

---

## **License**

MIT License © 2025 SatoshiVault Protocol Contributors
