<div align="center">

# Awesome Web3 CLI

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Curated list of **official CLI tools across the Web3 & blockchain ecosystem**.

Focused on CLIs directly executable via Bash by AI coding agents (Claude Code, Cursor, etc.).

</div>

## Contents

- [Ethereum Clients](#ethereum-clients)
- [Smart Contract Development](#smart-contract-development)
- [Chain CLIs](#chain-clis)
- [Security & Static Analysis](#security--static-analysis)
- [ZK & Privacy](#zk--privacy)
- [Data & Analytics](#data--analytics)
- [Storage & Infrastructure](#storage--infrastructure)
- [Cross-chain & IBC](#cross-chain--ibc)
- [Wallet, NFT & Governance](#wallet-nft--governance)

---

## Ethereum Clients

> Execution layer (EL) and consensus layer (CL) clients. Node operation, RPC access, validator management.

| Repository | Stars | Type | Last Updated | Description |
|:-----------|------:|:----:|:---:|:------------|
| [ethereum/go-ethereum](https://github.com/ethereum/go-ethereum) | ![](https://img.shields.io/github/stars/ethereum/go-ethereum?style=flat-square&logo=github) | `Official` | '26.03 | Geth — official Go Ethereum execution client |
| [paradigmxyz/reth](https://github.com/paradigmxyz/reth) | ![](https://img.shields.io/github/stars/paradigmxyz/reth?style=flat-square&logo=github) | `Official` | '26.03 | Reth — modular Rust Ethereum execution client |
| [erigontech/erigon](https://github.com/erigontech/erigon) | ![](https://img.shields.io/github/stars/erigontech/erigon?style=flat-square&logo=github) | `Official` | '26.03 | Erigon — efficiency-focused Ethereum execution client |
| [NethermindEth/nethermind](https://github.com/NethermindEth/nethermind) | ![](https://img.shields.io/github/stars/NethermindEth/nethermind?style=flat-square&logo=github) | `Official` | '26.03 | Nethermind — high-performance .NET execution client |
| [hyperledger/besu](https://github.com/hyperledger/besu) | ![](https://img.shields.io/github/stars/hyperledger/besu?style=flat-square&logo=github) | `Official` | '26.03 | Besu — enterprise-grade Java Ethereum execution client |
| [sigp/lighthouse](https://github.com/sigp/lighthouse) | ![](https://img.shields.io/github/stars/sigp/lighthouse?style=flat-square&logo=github) | `Official` | '26.03 | Lighthouse — Rust Ethereum consensus client |
| [prysmaticlabs/prysm](https://github.com/prysmaticlabs/prysm) | ![](https://img.shields.io/github/stars/prysmaticlabs/prysm?style=flat-square&logo=github) | `Official` | '26.03 | Prysm — Go Ethereum consensus client |
| [Consensys/teku](https://github.com/Consensys/teku) | ![](https://img.shields.io/github/stars/Consensys/teku?style=flat-square&logo=github) | `Official` | '26.03 | Teku — Java Ethereum consensus client |

## Smart Contract Development

> CLI frameworks for compiling, testing, and deploying smart contracts.

| Repository | Stars | Type | Last Updated | Description |
|:-----------|------:|:----:|:---:|:------------|
| [foundry-rs/foundry](https://github.com/foundry-rs/foundry) | ![](https://img.shields.io/github/stars/foundry-rs/foundry?style=flat-square&logo=github) | `Official` | '26.02 | Forge/Cast/Anvil — Solidity CLI-native toolkit |
| [NomicFoundation/hardhat](https://github.com/NomicFoundation/hardhat) | ![](https://img.shields.io/github/stars/NomicFoundation/hardhat?style=flat-square&logo=github) | `Official` | '26.02 | Hardhat — Ethereum development environment, `npx hardhat test` |
| [coral-xyz/anchor](https://github.com/coral-xyz/anchor) | ![](https://img.shields.io/github/stars/coral-xyz/anchor?style=flat-square&logo=github) | `Official` | '26.03 | Anchor — Solana program development framework, `anchor build/test/deploy` |
| [FuelLabs/sway](https://github.com/FuelLabs/sway) | ![](https://img.shields.io/github/stars/FuelLabs/sway?style=flat-square&logo=github) | `Official` | '26.03 | Sway language + `forc` CLI for Fuel smart contracts |
| [foundry-rs/starknet-foundry](https://github.com/foundry-rs/starknet-foundry) | ![](https://img.shields.io/github/stars/foundry-rs/starknet-foundry?style=flat-square&logo=github) | `Community` | '26.03 | Starknet Foundry — `sncast` CLI for Cairo contract deployment |
| [software-mansion/scarb](https://github.com/software-mansion/scarb) | ![](https://img.shields.io/github/stars/software-mansion/scarb?style=flat-square&logo=github) | `Official` | '26.03 | Scarb — Cairo package manager CLI (StarkNet) |
| [stx-labs/clarinet](https://github.com/stx-labs/clarinet) | ![](https://img.shields.io/github/stars/stx-labs/clarinet?style=flat-square&logo=github) | `Official` | '26.03 | Clarinet — Clarity smart contract CLI (Stacks/Bitcoin) |
| [dojoengine/dojo](https://github.com/dojoengine/dojo) | ![](https://img.shields.io/github/stars/dojoengine/dojo?style=flat-square&logo=github) | `Official` | '26.03 | Dojo — provable game/app development CLI on StarkNet |

## Chain CLIs

> Official CLIs for each blockchain ecosystem. Node operation, account management, transaction execution.

| Repository | Stars | Type | Last Updated | Description |
|:-----------|------:|:----:|:---:|:------------|
| [anza-xyz/agave](https://github.com/anza-xyz/agave) | ![](https://img.shields.io/github/stars/anza-xyz/agave?style=flat-square&logo=github) | `Official` | '26.03 | Solana official validator client, includes `solana` CLI |
| [MystenLabs/sui](https://github.com/MystenLabs/sui) | ![](https://img.shields.io/github/stars/MystenLabs/sui?style=flat-square&logo=github) | `Official` | '26.03 | Sui CLI — build/deploy/test Move-based smart contracts |
| [aptos-labs/aptos-core](https://github.com/aptos-labs/aptos-core) | ![](https://img.shields.io/github/stars/aptos-labs/aptos-core?style=flat-square&logo=github) | `Official` | '26.03 | Aptos CLI — Move contract development and network interaction |
| [cosmos/cosmos-sdk](https://github.com/cosmos/cosmos-sdk) | ![](https://img.shields.io/github/stars/cosmos/cosmos-sdk?style=flat-square&logo=github) | `Official` | '26.03 | Cosmos SDK — base framework for all Cosmos chain CLIs |
| [ignite/cli](https://github.com/ignite/cli) | ![](https://img.shields.io/github/stars/ignite/cli?style=flat-square&logo=github) | `Official` | '26.03 | Ignite CLI — scaffold/build Cosmos SDK PoS blockchains |
| [stacks-network/stacks-core](https://github.com/stacks-network/stacks-core) | ![](https://img.shields.io/github/stars/stacks-network/stacks-core?style=flat-square&logo=github) | `Official` | '26.03 | Stacks blockchain node CLI (Bitcoin layer) |
| [sei-protocol/sei-chain](https://github.com/sei-protocol/sei-chain) | ![](https://img.shields.io/github/stars/sei-protocol/sei-chain?style=flat-square&logo=github) | `Official` | '26.03 | Sei node CLI — parallelized EVM + Cosmos |
| [MinaProtocol/mina](https://github.com/MinaProtocol/mina) | ![](https://img.shields.io/github/stars/MinaProtocol/mina?style=flat-square&logo=github) | `Official` | '26.03 | Mina Protocol node CLI — constant-size blockchain with built-in ZK |
| [ton-org/blueprint](https://github.com/ton-org/blueprint) | ![](https://img.shields.io/github/stars/ton-org/blueprint?style=flat-square&logo=github) | `Official` | '26.03 | TON smart contract development CLI — write/test/deploy |
| [near/near-cli-rs](https://github.com/near/near-cli-rs) | ![](https://img.shields.io/github/stars/near/near-cli-rs?style=flat-square&logo=github) | `Official` | '26.03 | NEAR CLI (Rust) — account management, contract deployment, tx queries |
| [xJonathanLEI/starkli](https://github.com/xJonathanLEI/starkli) | ![](https://img.shields.io/github/stars/xJonathanLEI/starkli?style=flat-square&logo=github) | `Community` | '26.03 | Starknet CLI — blazing fast network interaction via starknet-rs |
| [ava-labs/avalanche-cli](https://github.com/ava-labs/avalanche-cli) | ![](https://img.shields.io/github/stars/ava-labs/avalanche-cli?style=flat-square&logo=github) | `Official` | '26.03 | Avalanche subnet creation/deployment/management CLI |
| [FuelLabs/fuelup](https://github.com/FuelLabs/fuelup) | ![](https://img.shields.io/github/stars/FuelLabs/fuelup?style=flat-square&logo=github) | `Official` | '26.02 | Fuel toolchain installer CLI (rustup-style) |
| [celestiaorg/celestia-node](https://github.com/celestiaorg/celestia-node) | ![](https://img.shields.io/github/stars/celestiaorg/celestia-node?style=flat-square&logo=github) | `Official` | '26.03 | Celestia DA node CLI — light/bridge/full nodes |
| [osmosis-labs/osmosis](https://github.com/osmosis-labs/osmosis) | ![](https://img.shields.io/github/stars/osmosis-labs/osmosis?style=flat-square&logo=github) | `Official` | '26.03 | Osmosis AMM node CLI (Cosmos chain) |
| [dydxprotocol/v4-chain](https://github.com/dydxprotocol/v4-chain) | ![](https://img.shields.io/github/stars/dydxprotocol/v4-chain?style=flat-square&logo=github) | `Official` | '26.03 | dYdX v4 protocol node CLI (Cosmos-based) |
| [penumbra-zone/penumbra](https://github.com/penumbra-zone/penumbra) | ![](https://img.shields.io/github/stars/penumbra-zone/penumbra?style=flat-square&logo=github) | `Official` | '26.03 | Penumbra — privacy-preserving DEX node/wallet CLI (Cosmos) |
| [InjectiveLabs/injective-chain-releases](https://github.com/InjectiveLabs/injective-chain-releases) | ![](https://img.shields.io/github/stars/InjectiveLabs/injective-chain-releases?style=flat-square&logo=github) | `Official` | '26.03 | Injective chain node binary CLI |
| [Layr-Labs/eigenlayer-cli](https://github.com/Layr-Labs/eigenlayer-cli) | ![](https://img.shields.io/github/stars/Layr-Labs/eigenlayer-cli?style=flat-square&logo=github) | `Official` | '25.11 | EigenLayer CLI — operator registration and AVS management |
| [r0gue-io/pop-cli](https://github.com/r0gue-io/pop-cli) | ![](https://img.shields.io/github/stars/r0gue-io/pop-cli?style=flat-square&logo=github) | `Official` | '26.03 | Pop CLI — all-in-one Polkadot development CLI |

## Security & Static Analysis

> Smart contract vulnerability detection, fuzzing, and formal verification CLIs.

| Repository | Stars | Type | Last Updated | Description |
|:-----------|------:|:----:|:---:|:------------|
| [crytic/slither](https://github.com/crytic/slither) | ![](https://img.shields.io/github/stars/crytic/slither?style=flat-square&logo=github) | `Official` | '26.02 | Solidity static analysis, run `slither .` to detect vulnerabilities |
| [ConsenSysDiligence/mythril](https://github.com/ConsenSysDiligence/mythril) | ![](https://img.shields.io/github/stars/ConsenSysDiligence/mythril?style=flat-square&logo=github) | `Official` | '26.02 | Symbolic execution analyzer, run `myth analyze` |
| [crytic/echidna](https://github.com/crytic/echidna) | ![](https://img.shields.io/github/stars/crytic/echidna?style=flat-square&logo=github) | `Official` | '26.02 | Property-based fuzzing, write and run invariant tests |
| [crytic/medusa](https://github.com/crytic/medusa) | ![](https://img.shields.io/github/stars/crytic/medusa?style=flat-square&logo=github) | `Official` | '26.02 | Parallelized coverage-guided Solidity fuzzer, Echidna alternative |
| [a16z/halmos](https://github.com/a16z/halmos) | ![](https://img.shields.io/github/stars/a16z/halmos?style=flat-square&logo=github) | `Official` | '25.08 | EVM symbolic testing, formal verification via CLI |
| [Cyfrin/aderyn](https://github.com/Cyfrin/aderyn) | ![](https://img.shields.io/github/stars/Cyfrin/aderyn?style=flat-square&logo=github) | `Official` | '26.02 | Rust-based Solidity static analyzer, complementary to Slither |
| [Certora/CertoraProver](https://github.com/Certora/CertoraProver) | ![](https://img.shields.io/github/stars/Certora/CertoraProver?style=flat-square&logo=github) | `Official` | '26.03 | Formal verification CLI, prove mathematical properties with `certoraRun` |
| [protofire/solhint](https://github.com/protofire/solhint) | ![](https://img.shields.io/github/stars/protofire/solhint?style=flat-square&logo=github) | `Community` | '26.02 | Solidity linter, enforce style and security rules |
| [sc-forks/solidity-coverage](https://github.com/sc-forks/solidity-coverage) | ![](https://img.shields.io/github/stars/sc-forks/solidity-coverage?style=flat-square&logo=github) | `Community` | '25.12 | Solidity test coverage, identify untested paths |
| [lidofinance/diffyscan](https://github.com/lidofinance/diffyscan) | ![](https://img.shields.io/github/stars/lidofinance/diffyscan?style=flat-square&logo=github) | `Official` | '26.03 | Diff GitHub source vs Etherscan-verified contracts |

## ZK & Privacy

> Zero-knowledge proof circuit authoring, compilation, and proof generation/verification CLIs.

| Repository | Stars | Type | Last Updated | Description |
|:-----------|------:|:----:|:---:|:------------|
| [iden3/snarkjs](https://github.com/iden3/snarkjs) | ![](https://img.shields.io/github/stars/iden3/snarkjs?style=flat-square&logo=github) | `Official` | '26.03 | zkSNARK JS/WASM implementation, proof generation/verification CLI |
| [risc0/risc0](https://github.com/risc0/risc0) | ![](https://img.shields.io/github/stars/risc0/risc0?style=flat-square&logo=github) | `Official` | '26.03 | RISC Zero zkVM CLI — verifiable RISC-V execution |
| [ZoKrates/ZoKrates](https://github.com/ZoKrates/ZoKrates) | ![](https://img.shields.io/github/stars/ZoKrates/ZoKrates?style=flat-square&logo=github) | `Official` | '26.03 | zkSNARK toolbox CLI for Ethereum |
| [Consensys/gnark](https://github.com/Consensys/gnark) | ![](https://img.shields.io/github/stars/Consensys/gnark?style=flat-square&logo=github) | `Official` | '26.03 | Fast Go zk-SNARK library/CLI |
| [iden3/circom](https://github.com/iden3/circom) | ![](https://img.shields.io/github/stars/iden3/circom?style=flat-square&logo=github) | `Official` | '26.03 | zkSNARK circuit compiler CLI |
| [succinctlabs/sp1](https://github.com/succinctlabs/sp1) | ![](https://img.shields.io/github/stars/succinctlabs/sp1?style=flat-square&logo=github) | `Official` | '26.03 | SP1 zkVM CLI — zero-knowledge proofs for RISC-V programs |
| [noir-lang/noir](https://github.com/noir-lang/noir) | ![](https://img.shields.io/github/stars/noir-lang/noir?style=flat-square&logo=github) | `Official` | '26.03 | Noir — ZK domain-specific language/CLI (Aztec) |
| [AztecProtocol/aztec-packages](https://github.com/AztecProtocol/aztec-packages) | ![](https://img.shields.io/github/stars/AztecProtocol/aztec-packages?style=flat-square&logo=github) | `Official` | '26.03 | Aztec sandbox/CLI — private smart contracts |
| [matter-labs/foundry-zksync](https://github.com/matter-labs/foundry-zksync) | ![](https://img.shields.io/github/stars/matter-labs/foundry-zksync?style=flat-square&logo=github) | `Official` | '26.03 | Foundry fork for zkSync, Solidity dev in ZK environment |
| [matter-labs/hardhat-zksync](https://github.com/matter-labs/hardhat-zksync) | ![](https://img.shields.io/github/stars/matter-labs/hardhat-zksync?style=flat-square&logo=github) | `Official` | '26.03 | Hardhat plugins for zkSync development |
| [matter-labs/zksync-cli](https://github.com/matter-labs/zksync-cli) | ![](https://img.shields.io/github/stars/matter-labs/zksync-cli?style=flat-square&logo=github) | `Official` | '26.01 | zkSync development CLI |
| [o1-labs/zkapp-cli](https://github.com/o1-labs/zkapp-cli) | ![](https://img.shields.io/github/stars/o1-labs/zkapp-cli?style=flat-square&logo=github) | `Official` | '26.03 | Mina Protocol zkApp creation CLI |

## Data & Analytics

> CLIs for querying onchain/offchain data, price feeds, and analytics.

| Repository | Stars | Type | Last Updated | Description |
|:-----------|------:|:----:|:---:|:------------|
| [Polymarket/polymarket-cli](https://github.com/Polymarket/polymarket-cli) | ![](https://img.shields.io/github/stars/Polymarket/polymarket-cli?style=flat-square&logo=github) | `Official` | '26.03 | Polymarket prediction market CLI — query markets/place orders/manage positions |
| [Tenderly/tenderly-cli](https://github.com/Tenderly/tenderly-cli) | ![](https://img.shields.io/github/stars/Tenderly/tenderly-cli?style=flat-square&logo=github) | `Official` | '26.03 | Smart contract monitoring/debugging/simulation CLI |
| [graphprotocol/graph-tooling](https://github.com/graphprotocol/graph-tooling) | ![](https://img.shields.io/github/stars/graphprotocol/graph-tooling?style=flat-square&logo=github) | `Official` | '26.03 | The Graph CLI — create/build/deploy subgraphs |
| [streamingfast/substreams](https://github.com/streamingfast/substreams) | ![](https://img.shields.io/github/stars/streamingfast/substreams?style=flat-square&logo=github) | `Official` | '26.03 | Substreams — blockchain streaming data engine CLI |
| [duneanalytics/dune-client](https://github.com/duneanalytics/dune-client) | ![](https://img.shields.io/github/stars/duneanalytics/dune-client?style=flat-square&logo=github) | `Official` | '26.03 | Dune Analytics API client — execute queries and retrieve results |
| [coingecko/coingecko-cli](https://github.com/coingecko/coingecko-cli) | ![](https://img.shields.io/github/stars/coingecko/coingecko-cli?style=flat-square&logo=github) | `Official` | '26.03 | CoinGecko CLI — real-time and historical crypto price data |

## Storage & Infrastructure

> Decentralized storage, MEV, and node deployment CLIs.

| Repository | Stars | Type | Last Updated | Description |
|:-----------|------:|:----:|:---:|:------------|
| [ipfs/kubo](https://github.com/ipfs/kubo) | ![](https://img.shields.io/github/stars/ipfs/kubo?style=flat-square&logo=github) | `Official` | '26.03 | Official IPFS Go implementation, `ipfs add/cat/pin` |
| [filecoin-project/lotus](https://github.com/filecoin-project/lotus) | ![](https://img.shields.io/github/stars/filecoin-project/lotus?style=flat-square&logo=github) | `Official` | '26.03 | Filecoin reference implementation — storage deals/retrieval/mining |
| [ArweaveTeam/arweave](https://github.com/ArweaveTeam/arweave) | ![](https://img.shields.io/github/stars/ArweaveTeam/arweave?style=flat-square&logo=github) | `Official` | '26.03 | Arweave permanent storage node/development CLI |
| [flashbots/mev-boost](https://github.com/flashbots/mev-boost) | ![](https://img.shields.io/github/stars/flashbots/mev-boost?style=flat-square&logo=github) | `Official` | '26.03 | MEV-Boost — block sourcing CLI for validators |
| [flashbots/rbuilder](https://github.com/flashbots/rbuilder) | ![](https://img.shields.io/github/stars/flashbots/rbuilder?style=flat-square&logo=github) | `Official` | '26.03 | rbuilder — blazing fast Rust MEV-Boost block builder |
| [NethermindEth/sedge](https://github.com/NethermindEth/sedge) | ![](https://img.shields.io/github/stars/NethermindEth/sedge?style=flat-square&logo=github) | `Official` | '26.03 | Sedge — one-click PoS validator/node setup CLI |
| [ethstaker-core/eth-docker](https://github.com/ethstaker-core/eth-docker) | ![](https://img.shields.io/github/stars/ethstaker-core/eth-docker?style=flat-square&logo=github) | `Community` | '26.03 | eth-docker — Docker automation for Ethereum node deployment |

## Cross-chain & IBC

> Cross-chain messaging, bridge, and IBC relay CLIs.

| Repository | Stars | Type | Last Updated | Description |
|:-----------|------:|:----:|:---:|:------------|
| [wormhole-foundation/wormhole](https://github.com/wormhole-foundation/wormhole) | ![](https://img.shields.io/github/stars/wormhole-foundation/wormhole?style=flat-square&logo=github) | `Official` | '26.03 | Wormhole cross-chain messaging protocol, includes CLI tools |
| [informalsystems/hermes](https://github.com/informalsystems/hermes) | ![](https://img.shields.io/github/stars/informalsystems/hermes?style=flat-square&logo=github) | `Official` | '26.03 | Hermes — Rust IBC relayer CLI |
| [LayerZero-Labs/devtools](https://github.com/LayerZero-Labs/devtools) | ![](https://img.shields.io/github/stars/LayerZero-Labs/devtools?style=flat-square&logo=github) | `Official` | '26.03 | LayerZero V2 — omnichain contract configuration/deployment CLI |

## Wallet, NFT & Governance

> Wallet management, NFT deployment, social/governance protocol CLIs.

| Repository | Stars | Type | Last Updated | Description |
|:-----------|------:|:----:|:---:|:------------|
| [MetaMask/snaps](https://github.com/MetaMask/snaps) | ![](https://img.shields.io/github/stars/MetaMask/snaps?style=flat-square&logo=github) | `Official` | '26.03 | MetaMask Snaps development CLI — build/test wallet extension plugins |
| [farcasterxyz/hub-monorepo](https://github.com/farcasterxyz/hub-monorepo) | ![](https://img.shields.io/github/stars/farcasterxyz/hub-monorepo?style=flat-square&logo=github) | `Official` | '26.03 | Farcaster Hub — decentralized social node/CLI |
| [safe-global/safe-cli](https://github.com/safe-global/safe-cli) | ![](https://img.shields.io/github/stars/safe-global/safe-cli?style=flat-square&logo=github) | `Official` | '26.03 | Safe (Gnosis) multisig wallet CLI |
| [metaplex-foundation/sugar](https://github.com/metaplex-foundation/sugar) | ![](https://img.shields.io/github/stars/metaplex-foundation/sugar?style=flat-square&logo=github) | `Official` | '25.11 | Sugar — Solana NFT collection deployment CLI (Candy Machine) |
| [unstoppabledomains/resolution](https://github.com/unstoppabledomains/resolution) | ![](https://img.shields.io/github/stars/unstoppabledomains/resolution?style=flat-square&logo=github) | `Official` | '26.03 | Blockchain domain resolution library/CLI |
| [FuelLabs/forc-wallet](https://github.com/FuelLabs/forc-wallet) | ![](https://img.shields.io/github/stars/FuelLabs/forc-wallet?style=flat-square&logo=github) | `Official` | '26.01 | forc-wallet — Fuel wallet management CLI plugin |
| [jup-ag/cli](https://github.com/jup-ag/cli) | ![](https://img.shields.io/github/stars/jup-ag/cli?style=flat-square&logo=github) | `Official` | '26.03 | Jupiter CLI — Solana DeFi aggregator (Spot/Perps/Lend) |

---

## Contributing

Found a missing CLI? Open an issue or submit a PR!

Selection criteria:
- Official organization or widely recognized community project
- Must have a CLI component (library/SDK-only excluded)
- Updated within the last 12 months

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)
