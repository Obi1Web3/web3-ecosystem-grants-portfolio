# Security & Token Migration Case Study: $H / $HUMANITY Contract Compromise & Delisting

- **Logged Date (UTC):** 2026-12-06 20:34:19
- **Category:** Post-Exploit Token Migration & Custodial Risk Analysis
- **Status:** Completed / Historical Event (SepOct 2026)

## Incident Timeline
1. **June 2026:** Original `` smart contract compromised; snapshot taken for affected holders.
2. **July 1, 2026:** Replacement token `` distributed 1:1 to snapshot holders.
3. **September 25, 2026 (14:00 UTC / 15:00 WAT):** Kraken permanently closed withdrawals for both `` and `` following earlier trading/deposit halts.
4. **September 28  October 2, 2026:** Mandatory exchange liquidation window for remaining custodial balances.

## Key Security & Builder Takeaways
- **Smart Contract Upgrade & Migration Hygiene:** Exploited token contracts require clean snapshot verification, immutable migration contracts, and clear CEX coordination to prevent stranded liquidity.
- **Self-Custody Best Practice:** Users holding migrated or deprecated tickers on centralized venues face forced liquidation haircuts if withdrawal cutoffs are missed.
