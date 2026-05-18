# Technical Docs

KASH is an ERC-20 token deployed on Optimism. This technical documentation describes the Layer 2 architecture, zero-tax transfer model, Kash Pay flow and core smart contract structure.

## Optimism Layer 2 architecture

KASH uses Optimism to support low-cost, fast-confirming payments. Optimistic Rollups allow the project to rely on Ethereum-aligned security assumptions while improving usability for frequent, lower-value transactions.

## Zero-tax transfer model

KASH is designed with 0% transaction tax at the contract level. The goal is simple transfer accounting: when a user sends 100 KASH, the recipient receives 100 KASH before any external network fee paid by the sender.

## Kash Payment Gateway flow

1. Merchant creates a KASH payment request.
2. User scans a QR code or opens a payment link.
3. User wallet signs the transaction on Optimism.
4. System verifies the transaction on-chain.
5. API returns confirmation to the website, POS or order system.
6. Merchant can hold KASH or use auto-swap to stablecoins if the feature is deployed.

## Core smart contract sample

```solidity
// SPDX-License-Identifier: MIT
pragma solidity 0.8.33;

contract Kash is ERC20, ERC20Burnable, Ownable {
    uint256 public constant MAX_SUPPLY = 52_000_000 ether;

    uint256 public maxLimit = 104_000 ether;

    bool public tradingOpen;
    bool public limitsActive = true;

    constructor() ERC20("Kash", "KASH") Ownable(msg.sender) {
        _mint(msg.sender, MAX_SUPPLY);
    }

    function startTrading() external onlyOwner {
        tradingOpen = true;
    }
}
```

## Security note

The code above is a simplified description and should not be treated as a production-ready deployment. Wallet limits, transaction limits, blacklist logic, owner permissions, burn behavior, upgrade policy and audit results should be documented before users are asked to interact with the contract.

## Pages to add

- Contract addresses.
- ABI and verified source.
- Events and errors.
- API authentication.
- SDK installation.
- Integration examples.
- Rate limits.
- Audit reports.
