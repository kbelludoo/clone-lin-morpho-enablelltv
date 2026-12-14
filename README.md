# clone-lin-morpho-enablelltv

Experimental **LIN** clone of Morpho Blue `enableLltv` leftover
(uint64-scale already leftover of `!isLltvEnabled[lltv]` one-way mapping latch;
cap leftover of `lltv < WAD` leftover of 10000 exclusive 100%, unlike
`setFee` leftover of `newFee <= MAX_FEE` leftover of 2500 inclusive 25%;
zero leftover of 0% LLTV allowed, `0 < WAD`;
disable leftover of no `disableLltv`;
then latch write 0→1).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_enablelltv.lin`](src/lin_morpho_enablelltv.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_enablelltv_c11.c`](test/oracles/morpho_enablelltv_c11.c)
- **Transpilable kernel:** [`test/oracles/morpho_enablelltv_kernel.c`](test/oracles/morpho_enablelltv_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_enablelltv/` and `make morpho-enablelltv-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/address/onlyOwner/msg.sender/emit. Not a production Morpho Blue LLTV allowlist.

Named goldens (uint64-scale leftover of `enableLltv`):

| id | inputs | result |
|---|---|---|
| already(0) | leftover of unset mapping | **0** |
| already(1) | leftover of ALREADY_SET one-way latch | **1** |
| zero_ok(0) | leftover of 0% LLTV allowed | **1** |
| disable_ok() | leftover of no disableLltv | **0** |
| cap_ok(8600) | leftover of 86% typical | **1** |
| cap_ok(9999) | leftover of exclusive WAD-1 | **1** |
| cap_ok(10000) | leftover of MAX_LLTV exclusive WAD | **0** |
| cap_ok(2501) | leftover of not setFee MAX_FEE | **1** |
| ok(0,8600) | leftover of first enable 86% | **1** |
| ok(1,8600) | leftover of ALREADY_SET | **0** |
| next(0,8600) | leftover of latch 0→1 | **1** |
| next(1,8600) | leftover of already fail-close | **0** |
| next(0,0) | leftover of 0% latch | **1** |
| is_enabled(1) | leftover of mapping | **1** |
| host WAD / I64MIN | leftover of uint256 | **ok=0** |

Current latch and LLTV are function arguments
(Solidity uses `onlyOwner`, `isLltvEnabled` mapping, `uint256`, and `emit`).
Distinct from `enableIrm` leftover of `ALREADY_SET` on address IRM with no MAX
cap (`clone-lin-morpho-enableirm`),
`setFee` leftover of `MAX_FEE` (`clone-lin-morpho-setfee`: inclusive 0.25e18,
per-market `lastUpdate`),
`setOwner` leftover of constructor ZERO vs ALREADY_SET identity rotate/disable
(`clone-lin-morpho-setowner`),
`setFeeRecipient` leftover of `ALREADY_SET` on feeRecipient
(`clone-lin-morpho-feerecipient`),
`createMarket` leftover of IRM_NOT_ENABLED + LLTV_NOT_ENABLED + MARKET_ALREADY_CREATED,
`_accrueInterest` leftover,
liquidate leftover LIF/isHealthy/seize, liquidate leftover bad-debt,
MathLib leftover, AdaptiveCurveIRM leftover, and SharesMathLib leftover.

## Reproduce proofs (in lin-open)

```
make morpho-enablelltv-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`address` / `onlyOwner` / `msg.sender` / `emit`.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.
