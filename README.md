# lib-mirror

Vendored smart contract libraries for YieldNest. Each source keeps its GitHub
path under `<owner>/<repository>/`.

## DeFi Saver actions

[Upstream snapshot](https://github.com/defisaver/defisaver-v3-contracts/tree/25b9372677ce6c8d77cd4d76e266332896115eb5/contracts/actions) from DeFi Saver's main branch.

[Mirrored actions](defisaver/defisaver-v3-contracts/contracts/actions) include all
370 Solidity files from the upstream actions directory. The mirror also includes
229 supporting Solidity files. All files retain their upstream paths and contents.

Upstream uses both `aavev4` and `aaveV4` in the actions directory. A Foundry
remapping resolves helper imports on case-sensitive filesystems.
Forge 1.11 may report eight unresolved imports during dependency scanning.
Solc resolves them during a full build. Use `forge build --force` after changes
to the Aave V4 helpers.

Run `forge build` from the repository root with Foundry. The build uses
Solidity 0.8.24 and requires no submodules or npm packages. With that compiler
already installed, use `forge build --offline`.

See the [upstream license](defisaver/defisaver-v3-contracts/LICENSE) and individual SPDX headers
for file-specific licensing.
