# lib-mirror

Vendored smart contract libraries for YieldNest.

## DeFi Saver actions

[Upstream snapshot](https://github.com/defisaver/defisaver-v3-contracts/tree/25b9372677ce6c8d77cd4d76e266332896115eb5/contracts/actions) from DeFi Saver's main branch.

The mirror includes all 370 Solidity files under `contracts/actions` and 229
supporting Solidity files. Upstream splits the Aave V4 actions between
`aavev4` and `aaveV4`. Both are under `contracts/actions/aaveV4` here so
relative imports resolve on case-sensitive filesystems. File contents are unchanged.

Run `forge build` from the repository root with Foundry. The build uses
Solidity 0.8.24 and requires no submodules or npm packages. With that compiler
already installed, use `forge build --offline`.

See the [upstream license](contracts/LICENSE) and individual SPDX headers
for file-specific licensing.
