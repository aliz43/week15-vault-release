# Release Notes v1.0.0 — Liquidity Vault (`aliz43`)

- **Wallet:** `B2M6bVA2Ak5XGuvhRsd1BR1FN8SZRcjfzECiFWxgVcMx`
- **Cluster:** Devnet
- **Status:** Completed (Weeks 6–15)

## Included Modules
- PDA-based vault state and token custody (`["vault", authority]`)
- Checked SPL / Token-2022 transfers for deposits and withdrawals
- Event emissions (`VaultInitialized`, `DepositEvent`, `WithdrawEvent`)
- Administrative pause flag (`set_paused`) and authority verification
- Read-only Devnet state query and verification test suite
