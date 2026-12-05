# Syndicate x Derive - RWA and Onchain Options/Perps Technical Notes

- **Campaign:** Syndicate x Derive (11 Tasks / 20 USDC Reward Pool)
- **Deadline:** December 8, 2026 (18:00 UTC)
- **Reviewer:** @Obi1Web3
- **Estimated Execution:** ~40 minutes
- **Status:** Ready for Execution

## 1. Protocol and RWA Architecture Scope

- **Protocol Focus:** Derive (formerly Lyra) - decentralized options, perpetuals, and structured yield protocol utilizing RWA-backed collateral and onchain portfolio margin.
- **Chain / Settlement Layer:** Derive Chain (OP Stack L2) and Arbitrum / Ethereum L1 bridges.
- **Core RWA and Margin Mechanics to Inspect:**
  - Yield-bearing RWA collateral onboarding (tokenized T-bills / basis-yield vaults) and haircut parameters.
  - Subaccount isolation vs. cross-margin risk engine behavior under volatility.
  - RFQ (Request-for-Quote) vs. CLOB (Central Limit Order Book) execution latency and settlement gas overhead.

## 2. 11-Task Execution and Security Checklist

- [ ] **Identity and Wallet Onboarding:** Connect EVM wallet on sndct.app and Derive dApp; verify SIWE signature domain and permissions.
- [ ] **RWA / Vault and Subaccount Inspection:** Inspect Derive portfolio margin / RWA yield vault UI, deposit/mint flow, and underlying ERC-20 / ERC-4626 token contracts.
- [ ] **Onchain Options / Perps Testing:** Execute required testnet/mainnet task actions while logging calldata and approval limits.
- [ ] **API / Subgraph and Contract Verification:** Record verified Derive Chain contract addresses, RPC block responsiveness, and API/WebSocket feed status.
- [ ] **Final Verification:** Confirm 11/11 tasks verified on Syndicate before Dec 8, 18:00 UTC cutoff.

## 3. Technical and Grant Portfolio Findings (Fill During Run)

- **Verified Contract / Vault Addresses:** 
- **RPC / Orderbook Latency Observation:** 
- **Risk / UX Takeaway for Builders:** 