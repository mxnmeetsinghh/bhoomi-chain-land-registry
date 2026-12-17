# Bhoomi Chain: Blockchain-Based Land Registry System for Fraud Prevention in India

An academic full-stack prototype demonstrating how Ethereum smart contracts can prevent property fraud, eliminate double-selling, and strengthen institutional accountability in Indian land administration—aligned with **UN SDG 16 (Peace, Justice and Strong Institutions)**.

* **Author:** Manmeet Singh (MCA – Blockchain Technology, Amity University Online, 2024–2026)
* **Type:** Major Project Proof-of-Concept (Hardhat Local Network)

## Problem Statement
Traditional paper-based and centralized digital land registries are vulnerable to forged sale deeds, double selling, insider record manipulation, and impersonation. This system replaces single-authority trust with cryptographic immutability and multi-party authorization.

## Key Fraud-Prevention Mechanisms
* **Three-Party Transfer Consent:** Ownership transfers require sequential on-chain approval from the **current owner** (initiates), **named buyer** (approves), and an **authorized government registrar** (finalizes). No single party can unilaterally transfer land.
* **Duplicate Registration Guard:** Uses a composite `keccak256(state | district | surveyNumber)` key in an O(1) mapping, making it impossible to register the same plot twice.
* **Active Transfer Lock:** Blocks any second transfer initiation while a transfer is pending (`activeTransferOfLand`), preventing double-selling fraud.
* **Cryptographic Document Verification:** Stores only the **SHA-256 hash** of sale deeds on-chain. Any modification—even a single character—fails verification via `verifyDocument()`.
* **Privacy-Preserving Identity Binding:** Links ownership records to SHA-256 hashes of national ID numbers rather than raw personal identifiers.
* **Permissionless Public Verification:** Anyone can verify true ownership and retrieve the complete, immutable ownership chain by survey number.

## Architecture & Tech Stack
* **Smart Contract Layer:** Solidity `0.8.24` (`LandRegistry.sol`), Hardhat `2.x`
* **Backend API Layer:** Node.js `18+`, Express.js `4.x`, `ethers.js v6` (6 REST endpoints for legacy government system integration)
* **Frontend Layer:** React `18`, MetaMask wallet integration (3 portals: Government Admin, Registrar, and Citizen)
* **Testing:** Hardhat, Chai, Mocha, Hardhat Gas Reporter

## Validation & Measured Results
* **Smart Contract Test Suite:** **23 / 23 tests passing (100%)** covering deployment, RBAC, duplicate prevention, full transfer lifecycle, public queries, and edge cases.
* **API Endpoint Testing:** All 6 REST endpoints verified via Postman (`POST /api/lands`, `GET /api/verify`, `GET /api/lands/:id/history`, `GET /api/owners/:address/lands`, `POST /api/lands/:id/verify-document`, `POST /api/transfers/:id/registrar-approve`).
* **Gas Cost Benchmarks (estimated at 20 Gwei):**
  * `registerLand()`: ~180,000 gas
  * `initiateTransfer()`: ~85,000 gas
  * `approveAsBuyer()`: ~30,000 gas
  * `approveAsRegistrar()`: ~95,000 gas
  * `rejectTransfer()`: ~28,000 gas
  * Public view functions (`verifyBySurveyNumber`, `getLandHistory`, `verifyDocument`): **0 gas (Free)**

## Security Analysis
* Protected against **reentrancy** (no external calls in state-modifying functions), **integer overflow/underflow** (Solidity 0.8.x built-in checks), and **access control bypass** (`onlyGovernment`, `onlyRegistrar`, explicit `require()` checks).

## Future Scope
* **IPFS** decentralized document storage (storing CIDs on-chain)
* **DigiLocker / e-KYC** integration and **salted identity hashes**
* **Layer 2 / Permissioned Deployment** (Polygon Supernets, Hyperledger Besu)
* **GIS Boundary Integration** and **multi-signature government governance**
```[cite: 5, 6, 7, 36, 40, 41, 42, 43, 45, 49, 50, 51, 61, 62, 76, 77]
