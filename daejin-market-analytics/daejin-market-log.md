# Daejin Prediction Markets — Binary Market Specification & Settlement Analysis

- **Timestamp (UTC):** 2026-12-02 11:52:00
- **Platform:** [daejin.xyz/prediction](https://daejin.xyz)
- **Network & Settlement Asset:** BNB Smart Chain (`USDC` order-book settlement)
- **Researcher Wallet:** `0xC5C...F20`
- **Author:** [`@Obi1Web3`](https://github.com)

## Inspected Market Specification
- **Market:** *Will Solana (SOL) reach $300 by December 31, 2026?* (`ID: 6adc41fb3c7f5a87c960da33`)
- **Oracle / Resolution Source:** CoinMarketCap `SOL/USD` spot price (cutoff: `2026-12-31 23:59 UTC`)
- **Observed Liquidity & Pricing:** `$318.78K` volume | `13` participants | `50.00¢ Yes` / `50.00¢ No`

## Key Architectural & Onboarding Findings (Informing Circle Arc Kit)
1. **Native Gas Friction on USDC Markets:** Although order-book trades settle in **USDC**, users with `0 BNB` cannot execute onchain orders (`"Not enough BNB for gas"`). Integrating **Circle Paymaster** (allowing users/agents to pay gas directly in USDC on Arc) directly eliminates this drop-off.
2. **Deterministic Oracle & Cutoff Rules:** Clear resolution rules (`CoinMarketCap SOL/USD` threshold + UTC expiry) prevent settlement ambiguity for automated agentic market participants.
3. **Bounded USDC Approvals:** Order-book and liquidity provider (`LP`) interactions require scoped ERC-20 `USDC` approvals rather than unlimited allowances.

## Verification Checklist
- [x] Connected wallet and inspected live USDC order-book parameters on `daejin.xyz/prediction`
- [x] Identified native-gas onboarding bottleneck (`0 BNB` blocking `USDC` execution) solved by Circle Paymaster
- [ ] Ported USDC Paymaster & bounded-approval settlement labs into `applied-security-and-dev-labs` for Arc Testnet
