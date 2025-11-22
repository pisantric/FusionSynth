# FusionSynth

A decentralized synthetic asset protocol for minting fusion energy derivatives backed by oracle-fed breakthrough milestones and next-generation power development indicators on the Stacks blockchain.

## Overview

FusionSynth enables users to create synthetic assets tied to the advancement of fusion energy technology. The protocol uses an oracle-based system to track fusion energy breakthroughs and power development indicators, which directly influence the value and collateralization requirements of minted synthetic assets.

## Features

- **Collateralized Synthetic Assets**: Mint fusion energy derivative tokens backed by STX collateral with a minimum 150% collateralization ratio
- **Oracle-Driven Valuation**: Dynamic fusion energy index updated by authorized oracles based on real-world fusion technology milestones
- **Milestone Tracking**: Record and verify fusion energy breakthroughs with quantifiable impact values
- **Power Development Indicators**: Track multiple weighted indicators that influence the fusion energy index
- **Position Management**: Deposit, withdraw, mint, and burn operations with automatic health checks
- **Transparent Collateral System**: All collateral positions are on-chain and verifiable

## Technical Specifications

### Blockchain Details
- **Blockchain**: Stacks
- **Smart Contract Language**: Clarity 3
- **Token Standard**: Fungible Token (SIP-010 compatible)
- **Minimum Collateral Ratio**: 150%
- **Base Fusion Energy Index**: 100

### Contract Architecture

The FusionSynth contract implements several key components:

1. **Fungible Token**: `fusion-synth-asset` - The synthetic asset token
2. **Collateral Management**: STX-based collateral system with position tracking
3. **Oracle Integration**: Authorized oracle for updating fusion energy metrics
4. **Milestone System**: Record breakthrough events with impact scoring (0-1000)
5. **Indicator System**: Weighted power development indicators (0-100 weight)

### Error Codes

- `u100`: Owner-only operation
- `u101`: Unauthorized oracle access
- `u102`: Insufficient collateral
- `u103`: Invalid amount
- `u104`: Position not found
- `u105`: Insufficient balance
- `u106`: Milestone not found
- `u107`: Invalid milestone value

## Installation

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) v1.0.0 or higher
- [Node.js](https://nodejs.org/) v14 or higher (for testing)
- Stacks wallet for deployment

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd FusionSynth
```

2. Navigate to the contract directory:
```bash
cd FusionSynth_contract
```

3. Install dependencies:
```bash
npm install
```

4. Verify the installation:
```bash
clarinet check
```

## Usage Examples

### Depositing Collateral

Users must deposit STX as collateral before minting synthetic assets:

```clarity
(contract-call? .FusionSynth deposit-collateral u1000000)
```

### Minting Synthetic Assets

After depositing sufficient collateral, mint fusion-synth-asset tokens:

```clarity
(contract-call? .FusionSynth mint-synth-asset u100)
```

The required collateral is calculated as:
```
required_collateral = (amount * fusion_energy_index * 150) / 100
```

### Burning Synthetic Assets

Reduce debt by burning synthetic assets:

```clarity
(contract-call? .FusionSynth burn-synth-asset u50)
```

### Withdrawing Collateral

Withdraw excess collateral while maintaining minimum collateralization:

```clarity
(contract-call? .FusionSynth withdraw-collateral u500000)
```

### Querying Position Health

Check if a position meets the minimum collateral ratio:

```clarity
(contract-call? .FusionSynth is-position-healthy tx-sender)
```

### Reading the Fusion Energy Index

View the current fusion energy index value:

```clarity
(contract-call? .FusionSynth get-fusion-energy-index)
```

## Contract Functions Documentation

### Public Functions

#### Oracle Management

**`set-oracle`**
```clarity
(define-public (set-oracle (new-oracle principal)))
```
Sets or updates the authorized oracle address. Only callable by contract owner.

**`update-fusion-index`**
```clarity
(define-public (update-fusion-index (new-index uint)))
```
Updates the fusion energy index. Only callable by the authorized oracle.

**`record-milestone`**
```clarity
(define-public (record-milestone (description (string-ascii 256)) (impact-value uint)))
```
Records a fusion breakthrough milestone with an impact value (0-1000). Automatically adjusts the fusion energy index based on the impact. Only callable by the authorized oracle.

**`update-power-indicator`**
```clarity
(define-public (update-power-indicator (indicator-name (string-ascii 64)) (value uint) (weight uint)))
```
Updates a power development indicator with a weighted value. Only callable by the authorized oracle.

#### User Operations

**`deposit-collateral`**
```clarity
(define-public (deposit-collateral (amount uint)))
```
Deposits STX as collateral into the user's position.

**`mint-synth-asset`**
```clarity
(define-public (mint-synth-asset (amount uint)))
```
Mints synthetic fusion energy assets. Requires sufficient collateral based on current fusion energy index and minimum collateral ratio.

**`burn-synth-asset`**
```clarity
(define-public (burn-synth-asset (amount uint)))
```
Burns synthetic assets to reduce the user's minted position.

**`withdraw-collateral`**
```clarity
(define-public (withdraw-collateral (amount uint)))
```
Withdraws STX collateral. Position must remain above minimum collateral ratio after withdrawal.

### Read-Only Functions

**`get-fusion-energy-index`**
Returns the current fusion energy index value.

**`get-user-position`**
```clarity
(define-read-only (get-user-position (user principal)))
```
Returns a user's collateral and minted amounts.

**`get-milestone`**
```clarity
(define-read-only (get-milestone (milestone-id uint)))
```
Returns details of a specific fusion milestone.

**`get-power-indicator`**
```clarity
(define-read-only (get-power-indicator (indicator-name (string-ascii 64))))
```
Returns details of a specific power development indicator.

**`get-collateral-ratio`**
```clarity
(define-read-only (get-collateral-ratio (user principal)))
```
Calculates and returns the collateral ratio for a user (as percentage).

**`get-balance`**
```clarity
(define-read-only (get-balance (account principal)))
```
Returns the synthetic asset balance of an account.

**`get-total-supply`**
Returns the total supply of synthetic assets in circulation.

**`get-total-collateral`**
Returns the total STX collateral locked in the protocol.

**`get-oracle-address`**
Returns the current authorized oracle address.

**`is-position-healthy`**
```clarity
(define-read-only (is-position-healthy (user principal)))
```
Checks if a user's position meets the minimum collateral ratio requirement.

## Deployment Guide

### Local Deployment (Devnet)

1. Start the local Clarinet console:
```bash
clarinet console
```

2. Deploy the contract:
```clarity
(contract-call? .FusionSynth get-fusion-energy-index)
```

### Testnet Deployment

1. Configure your testnet settings in `settings/Testnet.toml`

2. Deploy using Clarinet:
```bash
clarinet deploy --testnet
```

3. Verify deployment:
```bash
clarinet contract:verify FusionSynth --testnet
```

### Mainnet Deployment

1. Review and update `settings/Mainnet.toml`

2. Ensure adequate STX for deployment fees

3. Deploy to mainnet:
```bash
clarinet deploy --mainnet
```

4. Set the oracle address immediately after deployment:
```clarity
(contract-call? .FusionSynth set-oracle <oracle-principal>)
```

### Post-Deployment Setup

1. **Set Oracle Address**: Configure the authorized oracle principal
2. **Initialize Indicators**: Set up initial power development indicators
3. **Test Milestone Recording**: Record a test milestone to verify oracle functionality
4. **Verify Collateral System**: Test deposit and minting operations with small amounts

## Security Notes

### Collateralization

- The protocol enforces a minimum 150% collateralization ratio
- Users cannot withdraw collateral if it would drop their position below the minimum ratio
- Positions are checked automatically during mint and withdrawal operations
- No automated liquidation mechanism is implemented in version 1.0.0

### Oracle Trust Model

- The oracle address is set by the contract owner and has significant control over the protocol
- Oracle can update the fusion energy index, which affects all collateral requirements
- Milestone recording automatically adjusts the index based on impact values
- Consider implementing a multi-signature or DAO-controlled oracle for production use

### Access Controls

- Only the contract owner can set the oracle address
- Only the authorized oracle can update indices, milestones, and indicators
- Users can only manage their own positions
- No emergency pause or upgrade mechanism is implemented

### Known Limitations

1. **No Liquidation System**: Undercollateralized positions are not automatically liquidated
2. **Single Oracle**: Centralized oracle creates a single point of trust
3. **Index Manipulation**: Oracle has unilateral control over the fusion energy index
4. **No Price Feeds**: No external price validation for STX collateral value
5. **No Governance**: Protocol parameters are immutable after deployment

### Best Practices

- **Oracle Operations**: Implement robust off-chain monitoring and validation before updating indices
- **Collateral Management**: Monitor positions regularly and maintain collateral ratios above minimum
- **Testing**: Thoroughly test all operations on devnet and testnet before mainnet deployment
- **Gradual Rollout**: Start with conservative parameters and small collateral limits
- **Monitoring**: Implement off-chain monitoring for position health and system metrics
- **Auditing**: Conduct professional security audits before handling significant value

### Recommendations for Production

1. Implement a decentralized oracle network (e.g., multiple oracle sources with median calculations)
2. Add automated liquidation mechanisms for undercollateralized positions
3. Implement a governance system for parameter updates
4. Add emergency pause functionality
5. Include upgradeability patterns for critical fixes
6. Integrate with established price oracles for STX valuation
7. Add events/logging for better monitoring and analytics
8. Implement rate limiting on oracle updates
9. Add position health warnings and grace periods
10. Consider adding insurance or stability mechanisms

## License

This project is provided as-is for educational and development purposes. Review all code thoroughly and conduct professional audits before any production deployment.

## Contributing

This is a demonstration project. For production use cases, please conduct thorough security reviews and implement the recommended security enhancements.

## Support

For questions, issues, or discussions about the FusionSynth protocol, please refer to the project repository or contact the development team.

---

**Disclaimer**: This smart contract is experimental technology. Use at your own risk. The protocol has not been audited and should not be used with real funds without proper security review and testing.
