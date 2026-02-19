# MPC Resources

A collection of resources, documentation, and open-source projects related to Multi-Party Computation (MPC).

## Overview & Concepts

### Safeheron

- [MPC-TSS Protocol Overview](https://developer.safeheron.com/smn/technology_overview/mpc-tss-overview)
- [API Documentation](https://docs.safeheron.com/api/en.html#MPC%20Sign%20Introduction)
- [Policy Concepts](https://developer.safeheron.com/concepts/policy)
- [Business Integration Overview](https://developer.safeheron.com/smn/deployment_and_integration/business-integration-overview)
- [MPC Wallet & dYdX Secure Connections](https://safeheron.com/blog/mpc-wallet-dydx-secure-connections/)

### MPCVault

- [Overview](https://docs.mpcvault.com/api-reference/overview)
- [Architecture](https://docs.mpcvault.com/architecture)

### Articles & Blogs

- [What is an MPC Wallet? A Practical Overview for Startups & Institutions in 2026](https://fystack.io/blog/what-is-an-mpc-wallet-a-practical-overview-for-startups-institutions-in-2026)
- [MPC Wallet News 2026: Latest Updates on Leading MPC Service Providers](https://fystack.io/blog/mpc-wallet-news-2026-latest-updates-on-leading-mpc-service-providers?ref=ghost.fystack.io) (Fystack)
- [Recursive Zero-Knowledge Proofs](https://scryptplatform.medium.com/recursive-zero-knowledge-proofs-27f2d934f953)
- [Sign without Knowing the Private Key in ECDSA](https://scryptplatform.medium.com/sign-without-knowing-the-private-key-in-ecdsa-ca7411098c92)
- [Self-Hosted Crypto Payment Gateways with MPC Wallet Infrastructure](https://fystack.io/blog/self-hosted-crypto-payment-gateways-with-mpc-wallet-infrastructure?ref=ghost.fystack.io) (Fystack)
- [Hyper Wallet vs MPC Wallet: Choosing the Right Wallet Model for Security and Scale](https://fystack.io/blog/hyper-wallet-vs-mpc-wallet-choosing-the-right-wallet-model-for-security-and-scale)
- [Inside the Money Flow in Centralized Exchanges: MPC TEE at Work](https://fystack.io/blog/inside-the-money-flow-in-centralized-exchanges-mpc-tee-at-work)
- [DEK-KEK the industry standard to protect highly sensitive data (Part 1)](https://fystack.io/blog/dek-kek-the-industry-standard-to-protect-highly-sensitive-data-part-1)
- [MPC Wallets: The Critical Infrastructure for Enterprise-Grade Web3 Security](https://fystack.io/blog/mpc-wallets-the-critical-infrastructure-for-enterprise-grade-web3-security)

- [How MPC Wallets, KYT Screening, and Automated Consolidation Power Secure Crypto Payments](https://fystack.io/blog/how-mpc-wallets-kyt-screening-and-automated-consolidation-power-secure-crypto-payments)

## Open Source Projects

### Fystack MPCium

Resilient MPC (Multi-Party Computation) Nodes for Distributed Crypto Wallet Generation

- [Repository](https://github.com/fystack/mpcium)
- [Documentation](https://docs.fystack.io/mpcium)
- [DeepWiki Overview](https://deepwiki.com/fystack/mpcium/1-overview)
- [Why We Built Mpcium: The MPC Orchestration Layer Powering Fystack’s Wallet Infrastructure](https://fystack.io/blog/why-we-built-mpcium-the-mpc-orchestration-layer-powering-fystacks-wallet-infrastructure)

### MPC Wallet

- [Repository](https://github.com/Jahankohan/mpc_wallet/tree/main?tab=readme-ov-file)

## Libraries

### tss-lib (Binance)

- **What it is:** Threshold signature schemes (TSS) implementation for ECDSA and EdDSA.
- **Language:** Go
- **Repository:** https://github.com/binance-chain/tss-lib
- **Documentation:** https://github.com/binance-chain/tss-lib/blob/master/docs/README.md
- **DeepWiki Overview:** https://deepwiki.com/bnb-chain/tss-lib/1-overview
- **Background:** https://www.certik.com/resources/blog/threshold-cryptography-iii-binance-tss-libs-9-round-threshold-ecdsa

### multi-party-sig (Taurushq)

- **What it is:** Threshold signing implementation covering multiple protocols and signature types.
- **Language:** Go
- **Protocols:** CMP (ECDSA), FROST (Schnorr/Taproot), DKLS
- **Repository:** https://github.com/taurushq-io/multi-party-sig
- **Documentation:** https://github.com/taurushq-io/multi-party-sig/blob/main/docs/Threshold.md
- **DeepWiki Overview:** https://deepwiki.com/taurushq-io/multi-party-sig/1-overview

### cggmp21 / cggmp24 (LFDT-Lockness)

- **What it is:** Threshold ECDSA implementation based on the CGGMP24 paper.
- **Language:** Rust
- **Repository:** https://github.com/LFDT-Lockness/cggmp21
- **DeepWiki Overview:** https://deepwiki.com/LFDT-Lockness/cggmp21/1-overview
- **Crate:** https://crates.io/crates/cggmp24

### multi-party-sig-cpp (Safeheron)

- **What it is:** Multi-party threshold signing for ECDSA and Schnorr signatures.
- **Language:** C++
- **Protocols:** CMP (ECDSA), FROST (Schnorr)
- **Repository:** https://github.com/Safeheron/multi-party-sig-cpp

### cb-mpc (Coinbase)

- **What it is:** Open-source MPC cryptography library with specifications and theory documents.
- **Language:** C++17 (core), Go (wrappers/demos)
- **Includes:** EC-DKG, ECDSA-2PC, ECDSA-MPC, Schnorr, OT, ZKPs
- **Repository:** https://github.com/coinbase/cb-mpc
- **Documentation:** https://github.com/coinbase/cb-mpc/tree/main/docs
- **Benchmarks:** https://coinbase.github.io/cb-mpc
