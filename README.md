<div align="center">

# Awesome Web3 CLI

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Web3 & 블록체인 생태계의 공식 CLI 도구** 큐레이션 목록.

AI 코딩 에이전트(Claude Code, Cursor 등)에서 Bash를 통해 직접 실행 가능한 CLI 위주로 선정합니다.

</div>

## 목차

- [Ethereum 클라이언트](#ethereum-클라이언트)
- [스마트 컨트랙트 개발](#스마트-컨트랙트-개발)
- [체인 CLI](#체인-cli)
- [보안 & 정적 분석](#보안--정적-분석)
- [ZK & 프라이버시](#zk--프라이버시)
- [데이터 & 분석](#데이터--분석)
- [DeFi & 트레이딩](#defi--트레이딩)
- [스토리지 & 인프라](#스토리지--인프라)
- [크로스체인 & IBC](#크로스체인--ibc)
- [지갑, NFT & 거버넌스](#지갑-nft--거버넌스)

---

## Ethereum 클라이언트

> 실행 레이어(EL) 및 합의 레이어(CL) 클라이언트. 노드 운영, RPC 접근, 밸리데이터 관리.

| 레포지토리 | 스타 | 유형 | 마지막 업데이트 | 설명 |
|:-----------|------:|:----:|:---:|:------------|
| [ethereum/go-ethereum](https://github.com/ethereum/go-ethereum) | ![](https://img.shields.io/github/stars/ethereum/go-ethereum?style=flat-square&logo=github) | `Official` | '26.03 | Geth — Ethereum 공식 Go 실행 클라이언트, `geth` CLI |
| [paradigmxyz/reth](https://github.com/paradigmxyz/reth) | ![](https://img.shields.io/github/stars/paradigmxyz/reth?style=flat-square&logo=github) | `Official` | '26.03 | Reth — 모듈러 Rust Ethereum 실행 클라이언트 |
| [erigontech/erigon](https://github.com/erigontech/erigon) | ![](https://img.shields.io/github/stars/erigontech/erigon?style=flat-square&logo=github) | `Official` | '26.03 | Erigon — 효율 중심 Ethereum 실행 클라이언트 |
| [NethermindEth/nethermind](https://github.com/NethermindEth/nethermind) | ![](https://img.shields.io/github/stars/NethermindEth/nethermind?style=flat-square&logo=github) | `Official` | '26.03 | Nethermind — .NET 기반 고성능 실행 클라이언트 |
| [hyperledger/besu](https://github.com/hyperledger/besu) | ![](https://img.shields.io/github/stars/hyperledger/besu?style=flat-square&logo=github) | `Official` | '26.03 | Besu — 엔터프라이즈급 Java Ethereum 실행 클라이언트 |
| [sigp/lighthouse](https://github.com/sigp/lighthouse) | ![](https://img.shields.io/github/stars/sigp/lighthouse?style=flat-square&logo=github) | `Official` | '26.03 | Lighthouse — Rust 기반 Ethereum 합의 클라이언트 |
| [prysmaticlabs/prysm](https://github.com/prysmaticlabs/prysm) | ![](https://img.shields.io/github/stars/prysmaticlabs/prysm?style=flat-square&logo=github) | `Official` | '26.03 | Prysm — Go 기반 Ethereum 합의 클라이언트 |
| [Consensys/teku](https://github.com/Consensys/teku) | ![](https://img.shields.io/github/stars/Consensys/teku?style=flat-square&logo=github) | `Official` | '26.03 | Teku — Java 기반 Ethereum 합의 클라이언트 |

## 스마트 컨트랙트 개발

> 컴파일, 테스트, 배포를 위한 CLI 개발 프레임워크.

| 레포지토리 | 스타 | 유형 | 마지막 업데이트 | 설명 |
|:-----------|------:|:----:|:---:|:------------|
| [foundry-rs/foundry](https://github.com/foundry-rs/foundry) | ![](https://img.shields.io/github/stars/foundry-rs/foundry?style=flat-square&logo=github) | `Official` | '26.02 | Forge/Cast/Anvil — Solidity CLI 네이티브 툴킷 |
| [NomicFoundation/hardhat](https://github.com/NomicFoundation/hardhat) | ![](https://img.shields.io/github/stars/NomicFoundation/hardhat?style=flat-square&logo=github) | `Official` | '26.02 | Hardhat — Ethereum 개발 환경, `npx hardhat test` |
| [coral-xyz/anchor](https://github.com/coral-xyz/anchor) | ![](https://img.shields.io/github/stars/coral-xyz/anchor?style=flat-square&logo=github) | `Official` | '26.03 | Anchor — Solana 프로그램 개발 프레임워크, `anchor build/test/deploy` |
| [FuelLabs/sway](https://github.com/FuelLabs/sway) | ![](https://img.shields.io/github/stars/FuelLabs/sway?style=flat-square&logo=github) | `Official` | '26.03 | Sway 언어 + `forc` CLI — Fuel 스마트 컨트랙트 개발 |
| [foundry-rs/starknet-foundry](https://github.com/foundry-rs/starknet-foundry) | ![](https://img.shields.io/github/stars/foundry-rs/starknet-foundry?style=flat-square&logo=github) | `Community` | '26.03 | Starknet Foundry — `sncast` CLI로 Cairo 컨트랙트 배포/호출 |
| [software-mansion/scarb](https://github.com/software-mansion/scarb) | ![](https://img.shields.io/github/stars/software-mansion/scarb?style=flat-square&logo=github) | `Official` | '26.03 | Scarb — Cairo 패키지 매니저 CLI (StarkNet) |
| [stx-labs/clarinet](https://github.com/stx-labs/clarinet) | ![](https://img.shields.io/github/stars/stx-labs/clarinet?style=flat-square&logo=github) | `Official` | '26.03 | Clarinet — Clarity 스마트 컨트랙트 CLI (Stacks/Bitcoin) |
| [dojoengine/dojo](https://github.com/dojoengine/dojo) | ![](https://img.shields.io/github/stars/dojoengine/dojo?style=flat-square&logo=github) | `Official` | '26.03 | Dojo — StarkNet 기반 증명 가능 게임/앱 개발 CLI |

## 체인 CLI

> 각 블록체인 생태계의 공식 CLI. 노드 운영, 계정 관리, 트랜잭션 실행.

| 레포지토리 | 스타 | 유형 | 마지막 업데이트 | 설명 |
|:-----------|------:|:----:|:---:|:------------|
| [anza-xyz/agave](https://github.com/anza-xyz/agave) | ![](https://img.shields.io/github/stars/anza-xyz/agave?style=flat-square&logo=github) | `Official` | '26.03 | Solana 공식 밸리데이터 클라이언트, `solana` CLI 포함 |
| [MystenLabs/sui](https://github.com/MystenLabs/sui) | ![](https://img.shields.io/github/stars/MystenLabs/sui?style=flat-square&logo=github) | `Official` | '26.03 | Sui CLI — Move 기반 스마트 컨트랙트 빌드/배포/테스트 |
| [aptos-labs/aptos-core](https://github.com/aptos-labs/aptos-core) | ![](https://img.shields.io/github/stars/aptos-labs/aptos-core?style=flat-square&logo=github) | `Official` | '26.03 | Aptos CLI — Move 컨트랙트 개발 및 네트워크 상호작용 |
| [cosmos/cosmos-sdk](https://github.com/cosmos/cosmos-sdk) | ![](https://img.shields.io/github/stars/cosmos/cosmos-sdk?style=flat-square&logo=github) | `Official` | '26.03 | Cosmos SDK — 모든 Cosmos 체인 CLI의 기반 프레임워크 |
| [ignite/cli](https://github.com/ignite/cli) | ![](https://img.shields.io/github/stars/ignite/cli?style=flat-square&logo=github) | `Official` | '26.03 | Ignite CLI — Cosmos SDK 기반 PoS 블록체인 스캐폴딩/빌드 |
| [stacks-network/stacks-core](https://github.com/stacks-network/stacks-core) | ![](https://img.shields.io/github/stars/stacks-network/stacks-core?style=flat-square&logo=github) | `Official` | '26.03 | Stacks 블록체인 노드 CLI (Bitcoin 레이어) |
| [sei-protocol/sei-chain](https://github.com/sei-protocol/sei-chain) | ![](https://img.shields.io/github/stars/sei-protocol/sei-chain?style=flat-square&logo=github) | `Official` | '26.03 | Sei 노드 CLI — 병렬 EVM + Cosmos |
| [MinaProtocol/mina](https://github.com/MinaProtocol/mina) | ![](https://img.shields.io/github/stars/MinaProtocol/mina?style=flat-square&logo=github) | `Official` | '26.03 | Mina 프로토콜 노드 CLI — 고정 크기 블록체인 + ZK |
| [ton-org/blueprint](https://github.com/ton-org/blueprint) | ![](https://img.shields.io/github/stars/ton-org/blueprint?style=flat-square&logo=github) | `Official` | '26.03 | TON 스마트 컨트랙트 개발 CLI — 작성/테스트/배포 |
| [near/near-cli-rs](https://github.com/near/near-cli-rs) | ![](https://img.shields.io/github/stars/near/near-cli-rs?style=flat-square&logo=github) | `Official` | '26.03 | NEAR CLI (Rust) — 계정 관리, 컨트랙트 배포, 트랜잭션 조회 |
| [xJonathanLEI/starkli](https://github.com/xJonathanLEI/starkli) | ![](https://img.shields.io/github/stars/xJonathanLEI/starkli?style=flat-square&logo=github) | `Community` | '26.03 | Starknet CLI — starknet-rs 기반 고속 네트워크 상호작용 |
| [ava-labs/avalanche-cli](https://github.com/ava-labs/avalanche-cli) | ![](https://img.shields.io/github/stars/ava-labs/avalanche-cli?style=flat-square&logo=github) | `Official` | '26.03 | Avalanche 서브넷 생성/배포/관리 CLI |
| [FuelLabs/fuelup](https://github.com/FuelLabs/fuelup) | ![](https://img.shields.io/github/stars/FuelLabs/fuelup?style=flat-square&logo=github) | `Official` | '26.02 | Fuel 툴체인 인스톨러 CLI (rustup 스타일) |
| [celestiaorg/celestia-node](https://github.com/celestiaorg/celestia-node) | ![](https://img.shields.io/github/stars/celestiaorg/celestia-node?style=flat-square&logo=github) | `Official` | '26.03 | Celestia DA 노드 CLI — 라이트/브릿지/풀 노드 |
| [osmosis-labs/osmosis](https://github.com/osmosis-labs/osmosis) | ![](https://img.shields.io/github/stars/osmosis-labs/osmosis?style=flat-square&logo=github) | `Official` | '26.03 | Osmosis AMM 노드 CLI (Cosmos 체인) |
| [dydxprotocol/v4-chain](https://github.com/dydxprotocol/v4-chain) | ![](https://img.shields.io/github/stars/dydxprotocol/v4-chain?style=flat-square&logo=github) | `Official` | '26.03 | dYdX v4 프로토콜 노드 CLI (Cosmos 기반) |
| [penumbra-zone/penumbra](https://github.com/penumbra-zone/penumbra) | ![](https://img.shields.io/github/stars/penumbra-zone/penumbra?style=flat-square&logo=github) | `Official` | '26.03 | Penumbra — 프라이버시 보존 DEX 노드/지갑 CLI (Cosmos) |
| [InjectiveLabs/injective-chain-releases](https://github.com/InjectiveLabs/injective-chain-releases) | ![](https://img.shields.io/github/stars/InjectiveLabs/injective-chain-releases?style=flat-square&logo=github) | `Official` | '26.03 | Injective 체인 노드 바이너리 CLI |
| [Layr-Labs/eigenlayer-cli](https://github.com/Layr-Labs/eigenlayer-cli) | ![](https://img.shields.io/github/stars/Layr-Labs/eigenlayer-cli?style=flat-square&logo=github) | `Official` | '25.11 | EigenLayer CLI — 오퍼레이터 등록 및 AVS 관리 |
| [r0gue-io/pop-cli](https://github.com/r0gue-io/pop-cli) | ![](https://img.shields.io/github/stars/r0gue-io/pop-cli?style=flat-square&logo=github) | `Official` | '26.03 | Pop CLI — Polkadot 올인원 개발 CLI |

## 보안 & 정적 분석

> 스마트 컨트랙트 취약점 탐지, 퍼징, 정형 검증 CLI.

| 레포지토리 | 스타 | 유형 | 마지막 업데이트 | 설명 |
|:-----------|------:|:----:|:---:|:------------|
| [crytic/slither](https://github.com/crytic/slither) | ![](https://img.shields.io/github/stars/crytic/slither?style=flat-square&logo=github) | `Official` | '26.02 | Solidity 정적 분석, `slither .` 실행으로 취약점 탐지 |
| [ConsenSysDiligence/mythril](https://github.com/ConsenSysDiligence/mythril) | ![](https://img.shields.io/github/stars/ConsenSysDiligence/mythril?style=flat-square&logo=github) | `Official` | '26.02 | 심볼릭 실행 분석기, `myth analyze` 실행 |
| [crytic/echidna](https://github.com/crytic/echidna) | ![](https://img.shields.io/github/stars/crytic/echidna?style=flat-square&logo=github) | `Official` | '26.02 | 속성 기반 퍼징, 불변성 테스트 작성/실행 |
| [crytic/medusa](https://github.com/crytic/medusa) | ![](https://img.shields.io/github/stars/crytic/medusa?style=flat-square&logo=github) | `Official` | '26.02 | 병렬 커버리지 기반 Solidity 퍼저, Echidna 대안 |
| [a16z/halmos](https://github.com/a16z/halmos) | ![](https://img.shields.io/github/stars/a16z/halmos?style=flat-square&logo=github) | `Official` | '25.08 | EVM 심볼릭 테스팅, CLI 기반 정형 검증 |
| [Cyfrin/aderyn](https://github.com/Cyfrin/aderyn) | ![](https://img.shields.io/github/stars/Cyfrin/aderyn?style=flat-square&logo=github) | `Official` | '26.02 | Rust 기반 Solidity 정적 분석기, Slither 보완 |
| [Certora/CertoraProver](https://github.com/Certora/CertoraProver) | ![](https://img.shields.io/github/stars/Certora/CertoraProver?style=flat-square&logo=github) | `Official` | '26.03 | 정형 검증 CLI, `certoraRun`으로 수학적 속성 증명 |
| [protofire/solhint](https://github.com/protofire/solhint) | ![](https://img.shields.io/github/stars/protofire/solhint?style=flat-square&logo=github) | `Community` | '26.02 | Solidity 린터, 스타일/보안 규칙 적용 |
| [sc-forks/solidity-coverage](https://github.com/sc-forks/solidity-coverage) | ![](https://img.shields.io/github/stars/sc-forks/solidity-coverage?style=flat-square&logo=github) | `Community` | '25.12 | Solidity 테스트 커버리지, 미테스트 경로 식별 |
| [lidofinance/diffyscan](https://github.com/lidofinance/diffyscan) | ![](https://img.shields.io/github/stars/lidofinance/diffyscan?style=flat-square&logo=github) | `Official` | '26.03 | GitHub 소스 vs Etherscan 검증 컨트랙트 diff CLI |

## ZK & 프라이버시

> 영지식 증명 회로 작성, 컴파일, 증명 생성/검증 CLI.

| 레포지토리 | 스타 | 유형 | 마지막 업데이트 | 설명 |
|:-----------|------:|:----:|:---:|:------------|
| [iden3/snarkjs](https://github.com/iden3/snarkjs) | ![](https://img.shields.io/github/stars/iden3/snarkjs?style=flat-square&logo=github) | `Official` | '26.03 | zkSNARK JS/WASM 구현체, 증명 생성/검증 CLI |
| [risc0/risc0](https://github.com/risc0/risc0) | ![](https://img.shields.io/github/stars/risc0/risc0?style=flat-square&logo=github) | `Official` | '26.03 | RISC Zero zkVM CLI — RISC-V 프로그램 검증 가능 실행 |
| [ZoKrates/ZoKrates](https://github.com/ZoKrates/ZoKrates) | ![](https://img.shields.io/github/stars/ZoKrates/ZoKrates?style=flat-square&logo=github) | `Official` | '26.03 | Ethereum용 zkSNARK 툴박스 CLI |
| [Consensys/gnark](https://github.com/Consensys/gnark) | ![](https://img.shields.io/github/stars/Consensys/gnark?style=flat-square&logo=github) | `Official` | '26.03 | 고속 Go zk-SNARK 라이브러리/CLI |
| [iden3/circom](https://github.com/iden3/circom) | ![](https://img.shields.io/github/stars/iden3/circom?style=flat-square&logo=github) | `Official` | '26.03 | zkSNARK 회로 컴파일러 CLI |
| [succinctlabs/sp1](https://github.com/succinctlabs/sp1) | ![](https://img.shields.io/github/stars/succinctlabs/sp1?style=flat-square&logo=github) | `Official` | '26.03 | SP1 zkVM CLI — RISC-V 프로그램 영지식 증명 |
| [noir-lang/noir](https://github.com/noir-lang/noir) | ![](https://img.shields.io/github/stars/noir-lang/noir?style=flat-square&logo=github) | `Official` | '26.03 | Noir — 영지식 증명 도메인 특화 언어/CLI (Aztec) |
| [AztecProtocol/aztec-packages](https://github.com/AztecProtocol/aztec-packages) | ![](https://img.shields.io/github/stars/AztecProtocol/aztec-packages?style=flat-square&logo=github) | `Official` | '26.03 | Aztec 샌드박스/CLI — 프라이빗 스마트 컨트랙트 |
| [matter-labs/foundry-zksync](https://github.com/matter-labs/foundry-zksync) | ![](https://img.shields.io/github/stars/matter-labs/foundry-zksync?style=flat-square&logo=github) | `Official` | '26.03 | zkSync용 Foundry 포크, ZK 환경 Solidity 개발 |
| [matter-labs/hardhat-zksync](https://github.com/matter-labs/hardhat-zksync) | ![](https://img.shields.io/github/stars/matter-labs/hardhat-zksync?style=flat-square&logo=github) | `Official` | '26.03 | zkSync용 Hardhat 플러그인 |
| [matter-labs/zksync-cli](https://github.com/matter-labs/zksync-cli) | ![](https://img.shields.io/github/stars/matter-labs/zksync-cli?style=flat-square&logo=github) | `Official` | '26.01 | zkSync 개발 간소화 CLI |
| [o1-labs/zkapp-cli](https://github.com/o1-labs/zkapp-cli) | ![](https://img.shields.io/github/stars/o1-labs/zkapp-cli?style=flat-square&logo=github) | `Official` | '26.03 | Mina Protocol zkApp 생성 CLI |

## 데이터 & 분석

> 온체인/오프체인 데이터 조회, 가격 피드, 분석용 CLI.

| 레포지토리 | 스타 | 유형 | 마지막 업데이트 | 설명 |
|:-----------|------:|:----:|:---:|:------------|
| [Polymarket/polymarket-cli](https://github.com/Polymarket/polymarket-cli) | ![](https://img.shields.io/github/stars/Polymarket/polymarket-cli?style=flat-square&logo=github) | `Official` | '26.03 | Polymarket 예측 시장 CLI — 마켓 조회/주문/포지션 관리 |
| [Tenderly/tenderly-cli](https://github.com/Tenderly/tenderly-cli) | ![](https://img.shields.io/github/stars/Tenderly/tenderly-cli?style=flat-square&logo=github) | `Official` | '26.03 | 스마트 컨트랙트 모니터링/디버깅/시뮬레이션 CLI |
| [graphprotocol/graph-tooling](https://github.com/graphprotocol/graph-tooling) | ![](https://img.shields.io/github/stars/graphprotocol/graph-tooling?style=flat-square&logo=github) | `Official` | '26.03 | The Graph CLI — 서브그래프 생성/빌드/배포 |
| [streamingfast/substreams](https://github.com/streamingfast/substreams) | ![](https://img.shields.io/github/stars/streamingfast/substreams?style=flat-square&logo=github) | `Official` | '26.03 | Substreams — 블록체인 스트리밍 데이터 엔진 CLI |
| [duneanalytics/dune-client](https://github.com/duneanalytics/dune-client) | ![](https://img.shields.io/github/stars/duneanalytics/dune-client?style=flat-square&logo=github) | `Official` | '26.03 | Dune Analytics API 클라이언트 — 쿼리 실행/결과 조회 |
| [coingecko/coingecko-cli](https://github.com/coingecko/coingecko-cli) | ![](https://img.shields.io/github/stars/coingecko/coingecko-cli?style=flat-square&logo=github) | `Official` | '26.03 | CoinGecko CLI — 실시간/과거 크립토 가격 데이터, 인터랙티브 TUI |
| [cointop-sh/cointop](https://github.com/cointop-sh/cointop) | ![](https://img.shields.io/github/stars/cointop-sh/cointop?style=flat-square&logo=github) | `Community` | '26.04 | cointop — 인터랙티브 터미널 암호화폐 가격 추적 |
| [coinmarketcap-official/CoinMarketCap-CLI](https://github.com/coinmarketcap-official/CoinMarketCap-CLI) | ![](https://img.shields.io/github/stars/coinmarketcap-official/CoinMarketCap-CLI?style=flat-square&logo=github) | `Official` | '26.04 | CoinMarketCap CLI — 시장 데이터/히스토리/모니터링 |
| [nansen-ai/nansen-cli](https://github.com/nansen-ai/nansen-cli) | ![](https://img.shields.io/github/stars/nansen-ai/nansen-cli?style=flat-square&logo=github) | `Official` | '26.04 | Nansen CLI — 스마트 머니 분석/온체인 데이터 조회 |
| [DeSpread/3ridge-cli](https://github.com/DeSpread/3ridge-cli) | ![](https://img.shields.io/github/stars/DeSpread/3ridge-cli?style=flat-square&logo=github) | `Official` | '26.04 | 3ridge CLI — 캠페인/리더보드/리워드 데이터 + MCP 서버 |

## DeFi & 트레이딩

> DeFi 프로토콜 상호작용, 트레이딩, 스테이킹, 거버넌스 CLI.

| 레포지토리 | 스타 | 유형 | 마지막 업데이트 | 설명 |
|:-----------|------:|:----:|:---:|:------------|
| [chrisling-dev/hyperliquid-cli](https://github.com/chrisling-dev/hyperliquid-cli) | ![](https://img.shields.io/github/stars/chrisling-dev/hyperliquid-cli?style=flat-square&logo=github) | `Community` | '26.04 | Hyperliquid DEX CLI — 고성능 저지연 트레이딩/모니터링 |
| [lidofinance/lido-cli](https://github.com/lidofinance/lido-cli) | ![](https://img.shields.io/github/stars/lidofinance/lido-cli?style=flat-square&logo=github) | `Official` | '26.02 | Lido CLI — 리퀴드 스테이킹 프로토콜 운영 도구 |
| [bgd-labs/aave-cli](https://github.com/bgd-labs/aave-cli) | ![](https://img.shields.io/github/stars/bgd-labs/aave-cli?style=flat-square&logo=github) | `Official` | '26.02 | Aave CLI — 거버넌스 제안 리포트 생성 |

## 스토리지 & 인프라

> 탈중앙 스토리지, MEV, 노드 배포 CLI.

| 레포지토리 | 스타 | 유형 | 마지막 업데이트 | 설명 |
|:-----------|------:|:----:|:---:|:------------|
| [ipfs/kubo](https://github.com/ipfs/kubo) | ![](https://img.shields.io/github/stars/ipfs/kubo?style=flat-square&logo=github) | `Official` | '26.03 | IPFS 공식 Go 구현체, `ipfs add/cat/pin` |
| [filecoin-project/lotus](https://github.com/filecoin-project/lotus) | ![](https://img.shields.io/github/stars/filecoin-project/lotus?style=flat-square&logo=github) | `Official` | '26.03 | Filecoin 레퍼런스 구현체 — 스토리지 딜/검색/채굴 |
| [ArweaveTeam/arweave](https://github.com/ArweaveTeam/arweave) | ![](https://img.shields.io/github/stars/ArweaveTeam/arweave?style=flat-square&logo=github) | `Official` | '26.03 | Arweave 영구 스토리지 노드/개발 CLI |
| [flashbots/mev-boost](https://github.com/flashbots/mev-boost) | ![](https://img.shields.io/github/stars/flashbots/mev-boost?style=flat-square&logo=github) | `Official` | '26.03 | MEV-Boost — 밸리데이터용 MEV 블록 소싱 CLI |
| [flashbots/rbuilder](https://github.com/flashbots/rbuilder) | ![](https://img.shields.io/github/stars/flashbots/rbuilder?style=flat-square&logo=github) | `Official` | '26.03 | rbuilder — Rust 기반 고속 MEV-Boost 블록 빌더 |
| [NethermindEth/sedge](https://github.com/NethermindEth/sedge) | ![](https://img.shields.io/github/stars/NethermindEth/sedge?style=flat-square&logo=github) | `Official` | '26.03 | Sedge — PoS 밸리데이터/노드 원클릭 셋업 CLI |
| [gochain/web3](https://github.com/gochain/web3) | ![](https://img.shields.io/github/stars/gochain/web3?style=flat-square&logo=github) | `Official` | '26.03 | Web3 CLI — EVM 체인 범용 상호작용 (잔액/트랜잭션/컨트랙트) |
| [PinataCloud/pinata-cli](https://github.com/PinataCloud/pinata-cli) | ![](https://img.shields.io/github/stars/PinataCloud/pinata-cli?style=flat-square&logo=github) | `Official` | '26.03 | Pinata CLI — IPFS 파일 업로드/핀닝 관리 |

## 크로스체인 & IBC

> 크로스체인 메시징, 브릿지, IBC 릴레이 CLI.

| 레포지토리 | 스타 | 유형 | 마지막 업데이트 | 설명 |
|:-----------|------:|:----:|:---:|:------------|
| [wormhole-foundation/wormhole](https://github.com/wormhole-foundation/wormhole) | ![](https://img.shields.io/github/stars/wormhole-foundation/wormhole?style=flat-square&logo=github) | `Official` | '26.03 | Wormhole 크로스체인 메시징 프로토콜, CLI 도구 포함 |
| [informalsystems/hermes](https://github.com/informalsystems/hermes) | ![](https://img.shields.io/github/stars/informalsystems/hermes?style=flat-square&logo=github) | `Official` | '26.03 | Hermes — Rust 기반 IBC 릴레이어 CLI |
| [LayerZero-Labs/devtools](https://github.com/LayerZero-Labs/devtools) | ![](https://img.shields.io/github/stars/LayerZero-Labs/devtools?style=flat-square&logo=github) | `Official` | '26.03 | LayerZero V2 — 옴니체인 컨트랙트 설정/배포 CLI |

## 지갑, NFT & 거버넌스

> 지갑 관리, NFT 배포, 소셜/거버넌스 프로토콜 CLI.

| 레포지토리 | 스타 | 유형 | 마지막 업데이트 | 설명 |
|:-----------|------:|:----:|:---:|:------------|
| [MetaMask/snaps](https://github.com/MetaMask/snaps) | ![](https://img.shields.io/github/stars/MetaMask/snaps?style=flat-square&logo=github) | `Official` | '26.03 | MetaMask Snaps 개발 CLI — 지갑 확장 플러그인 빌드/테스트 |
| [farcasterxyz/hub-monorepo](https://github.com/farcasterxyz/hub-monorepo) | ![](https://img.shields.io/github/stars/farcasterxyz/hub-monorepo?style=flat-square&logo=github) | `Official` | '26.03 | Farcaster Hub — 탈중앙 소셜 노드/CLI |
| [safe-global/safe-cli](https://github.com/safe-global/safe-cli) | ![](https://img.shields.io/github/stars/safe-global/safe-cli?style=flat-square&logo=github) | `Official` | '26.03 | Safe (Gnosis) 멀티시그 지갑 CLI |
| [metaplex-foundation/sugar](https://github.com/metaplex-foundation/sugar) | ![](https://img.shields.io/github/stars/metaplex-foundation/sugar?style=flat-square&logo=github) | `Official` | '25.11 | Sugar — Solana NFT 컬렉션 배포 CLI (Candy Machine) |
| [unstoppabledomains/resolution](https://github.com/unstoppabledomains/resolution) | ![](https://img.shields.io/github/stars/unstoppabledomains/resolution?style=flat-square&logo=github) | `Official` | '26.03 | 블록체인 도메인 해석 라이브러리/CLI |
| [FuelLabs/forc-wallet](https://github.com/FuelLabs/forc-wallet) | ![](https://img.shields.io/github/stars/FuelLabs/forc-wallet?style=flat-square&logo=github) | `Official` | '26.01 | forc-wallet — Fuel 지갑 관리 CLI 플러그인 |
| [jup-ag/cli](https://github.com/jup-ag/cli) | ![](https://img.shields.io/github/stars/jup-ag/cli?style=flat-square&logo=github) | `Official` | '26.03 | Jupiter CLI — Solana DeFi 집계기 (Spot/Perps/Lend) |
| [ProjectOpenSea/opensea-cli](https://github.com/ProjectOpenSea/opensea-cli) | ![](https://img.shields.io/github/stars/ProjectOpenSea/opensea-cli?style=flat-square&logo=github) | `Official` | '26.03 | OpenSea CLI — NFT 마켓플레이스 API 조회/데이터 추출 |

---

## 기여

빠진 CLI를 찾으셨나요? 이슈를 열거나 PR을 제출해 주세요!

선정 기준:
- 공식 조직 또는 널리 인정받는 커뮤니티 프로젝트
- CLI 실행이 가능한 도구 (라이브러리/SDK만 있는 경우 제외)
- 최근 12개월 내 업데이트

## 라이선스

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)
