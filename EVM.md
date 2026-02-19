# EVM, Smart Accounts (EIP-7702), and Paymasters

This page is a developer-oriented starting point for understanding the EVM execution model, smart accounts / account abstraction, and paymasters (gas sponsorship).

## Overview & Concepts

### EVM (Ethereum Virtual Machine)

The EVM is Ethereum's deterministic runtime. Every execution client runs the same computation and reaches the same state transition.

- **State machine:** Ethereum is best modeled as a distributed state machine, not just a ledger.
- **Accounts:** Two primary forms exist at the protocol level:
  - **EOA:** controlled by a private key, can originate transactions, has no code.
  - **Contract account:** has code, runs on calls, cannot originate transactions on its own.
- **Transactions vs calls:**
  - A **transaction** originates from an EOA (or an EOA-like account per newer proposals) and can create a contract or call an address.
  - A **message call** is an internal EVM call created by executing code (e.g., `CALL`, `DELEGATECALL`).
- **Gas:** execution is metered. Users pay for computation and storage effects (including calldata costs).
- **Memory model (high-level):**
  - **Calldata:** read-only input bytes to a call/transaction.
  - **Memory:** transient, per-call-frame.
  - **Storage:** persistent, per-account key–value state.
  - **Transient storage:** per-transaction key–value (cleared after the tx).
- **Execution model:**
  - **Stack-based architecture:** The EVM uses a stack with a maximum depth of 1024 items, each 256 bits.
  - **Opcodes:** Instructions like `ADD`, `MUL`, `SSTORE`, `CALL` that manipulate the stack and state.
  - **Program counter:** Tracks the current instruction being executed.
  - **Context:** Each call has its own execution context (caller, value, gas, calldata).
- **State transitions:**
  - Each transaction causes a deterministic state transition: `σ' = Υ(σ, T)` where σ is the world state and T is a transaction.
  - State includes account balances, nonces, storage, and code.

Core reference: [Ethereum Virtual Machine (EVM)](https://ethereum.org/developers/docs/evm/).

### Smart accounts and account abstraction

“Smart account” usually means an account with programmable validation/execution logic (e.g., multisig, passkeys, session keys, spending limits) plus UX improvements (batching, gas sponsorship, paying gas with tokens).

There are two commonly discussed approaches today:

#### ERC-4337 (account abstraction without consensus changes)

ERC-4337 introduces a higher-layer flow using a **UserOperation** object, an **alt mempool**, and an on-chain **EntryPoint** contract. Bundlers package UserOperations and submit them on-chain.

- **EntryPoint:** the singleton router that validates and executes UserOperations.
  - Current version: EntryPoint v0.7 (latest) and v0.6 (widely deployed)
  - Handles validation, execution, and gas accounting
  - Enforces storage access rules during validation to prevent DoS
- **Bundler:** a node that simulates and submits bundles (and gets reimbursed).
  - Runs off-chain simulation to prevent reverts
  - Aggregates multiple UserOperations into a single transaction
  - Receives compensation from accounts/paymasters
- **Account contract:** validates signatures and pays fees (directly or via a paymaster).
  - Must implement `IAccount` interface with `validateUserOp` function
  - Can batch multiple operations in a single UserOperation
  - Supports modular validation (plugins, session keys, etc.)
- **Paymaster (optional):** sponsors gas (or enables paying gas in ERC-20) with custom policy.
  - Must implement `IPaymaster` interface
  - Can sponsor gas or accept ERC-20 tokens for gas payment
  - Requires staking ETH in EntryPoint for sybil resistance

**Key benefits:**

- No consensus changes required (works on any EVM chain)
- Flexible signature schemes (multisig, passkeys, social recovery)
- Gas abstraction (sponsor gas or pay with tokens)
- Batched transactions (multiple operations in one UserOp)

Good starting references:

- [ERC-4337 spec](https://github.com/ethereum/ercs/blob/master/ERCS/erc-4337.md)
- [ERC-4337 documentation](https://docs.erc4337.io/index.html)

#### EIP-7702 (set code for EOAs / EOA delegation)

EIP-7702 introduces a new transaction type that lets an EOA set a special “delegation indicator” as its code, pointing to an implementation contract. This makes the EOA behave “smart-account-like” without migrating to a new address.

- **Key idea:** an EOA can “delegate execution” to code at another address via a delegation designator (`0xef0100 || address`).
- **Transaction type:** Introduces a new transaction type (0x04) with an `authorization_list` field.
- **Authorization list:** Contains tuples of `(chain_id, address, nonce, y_parity, r, s)` signed by the EOA.
- **Temporary delegation:** The delegation is set per-transaction and reverts after execution (unless made permanent).
- **Compatibility:** designed to be complementary with ERC-4337 infrastructure (bundlers/paymasters can still be used).
  - EOAs can become smart accounts and use ERC-4337 UserOperations
  - Enables batching, gas sponsorship, and custom validation for EOAs
- **Important caution:** wallets are expected to tightly control what code users delegate to.
  - Malicious delegation code could drain the EOA
  - Wallets should maintain allowlists of trusted implementation contracts

**Key benefits:**

- No need to migrate funds to a new smart account address
- Keep existing EOA address and reputation
- Opt-in per transaction (can use EOA normally when not delegating)
- Native protocol support (more efficient than pure ERC-4337)

**Pectra upgrade:** EIP-7702 is scheduled for the Pectra upgrade (Prague + Electra).

Primary reference: [EIP-7702: Set Code for EOAs](https://eips.ethereum.org/EIPS/eip-7702).

#### Note: EIP-7703 is not a smart-account EIP

EIP-7703 is a **core gas-cost proposal** (“Increase calldata cost”), not a smart account standard. It can still matter for smart accounts because ERC-4337 UserOperations and batched executions can be calldata-heavy.

Reference: [EIP-7703: Increase calldata cost](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-7703.md).

### Paymasters (gas sponsorship)

In ERC-4337, a paymaster is a contract that can pay gas for a UserOperation under custom rules.

- **Where it fits:** `paymasterAndData` in the UserOperation triggers paymaster validation.
- **Lifecycle (simplified):**
  - `EntryPoint` calls `validatePaymasterUserOp(...)` during validation.
    - Paymaster checks if it will sponsor this operation
    - Returns validation data and context for postOp
  - `EntryPoint` calls `postOp(...)` after execution for accounting/finalization.
    - Receives actual gas used and success/failure status
    - Can charge the user account or update internal accounting
- **Security model:** paymasters must stake/deposit, and are exposed to griefing if they sponsor “bad” ops. Strong simulation and tight policies are essential.
  - Must deposit ETH in EntryPoint to cover gas costs
  - Stake is slashed if paymaster causes validation failures
  - Rate limiting and allowlists are common protection mechanisms

**Common paymaster types:**

1. **Verifying Paymaster:** Requires off-chain signature from paymaster service
   - Paymaster service decides which operations to sponsor
   - Signature proves approval and prevents unauthorized sponsorship
   - Most flexible for custom business logic

2. **Token Paymaster (ERC-20):** Accepts ERC-20 tokens for gas payment
   - User pays gas in USDC, DAI, or other tokens
   - Paymaster swaps tokens for ETH to cover gas
   - Requires oracle for token pricing

3. **Deposit Paymaster:** Users pre-deposit funds into paymaster
   - Simpler accounting model
   - No per-operation signatures needed
   - Good for subscription or prepaid models

4. **Sponsorship Paymaster:** Unconditionally sponsors operations
   - Used for onboarding or promotional campaigns
   - Requires strict rate limiting to prevent abuse
   - Often combined with allowlists

Good starting reference: [Paymasters (ERC-4337 docs)](https://docs.erc4337.io/paymasters/index.html).

## Articles & Blogs

### EVM Fundamentals

- [Ethereum Virtual Machine (EVM)](https://ethereum.org/developers/docs/evm/)
- [Understanding the Yellow Paper's EVM Specs](https://ethereum.org/developers/tutorials/yellow-paper-evm/)
- [EVM Opcodes Reference](https://www.evm.codes/)
- [Ethereum Execution Layer Specification](https://github.com/ethereum/execution-specs)
- [Ethereum Beige Paper (Simplified Yellow Paper)](https://github.com/chronaeon/beigepaper)

### Account Abstraction

- [You Could Have Invented Account Abstraction: Part 1](https://www.alchemy.com/blog/account-abstraction)
- [Account Abstraction Part 2: Sponsoring Transactions Using Paymasters](https://www.alchemy.com/blog/account-abstraction-paymasters)
- [Account Abstraction Part 3: Wallet Creation](https://www.alchemy.com/blog/account-abstraction-wallet-creation)
- [Account Abstraction Part 4: Aggregate Signatures](https://www.alchemy.com/blog/account-abstraction-aggregate-signatures)
- [ERC-4337 Documentation](https://docs.erc4337.io/index.html)
- [You Could Have Invented Account Abstraction (Paradigm)](https://www.paradigm.xyz/2023/06/account-abstraction)
- [Account Abstraction: Past, Present, Future (Vitalik)](https://notes.ethereum.org/@vbuterin/account_abstraction_roadmap)
- [ERC-4337 Deep Dive (Alchemy)](https://www.alchemy.com/blog/account-abstraction)
- [Building with Account Abstraction (Stackup)](https://docs.stackup.sh/docs)
- [Account Abstraction for Everyone (Biconomy)](https://www.biconomy.io/post/account-abstraction-for-everyone)
- [ERC-7579: Minimal Modular Smart Accounts](https://eips.ethereum.org/EIPS/eip-7579)
- [EIP-7702 Permissions Demo](https://7702.zerodev.app/#permissions)

### EIP-7702 & Pectra Upgrade

- [EIP-7702: Set Code for EOAs](https://eips.ethereum.org/EIPS/eip-7702)
- [Prepare for EIP-7702 and the Ethereum Pectra Upgrade (Alchemy)](https://www.alchemy.com/blog/eip-7702-ethereum-pectra-hardfork)
- [EIP-7702 Implementation Guide (QuickNode)](https://www.quicknode.com/guides/ethereum-development/smart-contracts/eip-7702-smart-accounts)
- [EIP-7702 Explained (Consensys)](https://consensys.io/blog/eip-7702-explained)
- [Pectra Upgrade Overview](https://ethereum.org/en/roadmap/pectra/)
- [What EIP-7702 Means for MetaMask and Other Wallets](https://www.alchemy.com/blog/eip-7702-metamask-and-wallets)
- [EIP-7702: Quick Integration Guide for Ethereum Developers Post-Pectra](https://www.alchemy.com/blog/eip-7702-ethereum-pectra-hardfork)
- [Securing EIP-7702 Upgrades: A Proxy Pattern for Safe EOA-to-Smart Wallet Transitions](https://blog.base.dev/securing-eip-7702-upgrades)
- [EIP-7702 Permissions Demo](https://7702.zerodev.app/#permissions)

### Paymasters

- [Paymasters (ERC-4337 Documentation)](https://docs.erc4337.io/paymasters/index.html)
- [Understanding Paymasters (Pimlico)](https://docs.pimlico.io/conceptual-guides/paymasters)
- [Gas Sponsorship Strategies (ZeroDev)](https://docs.zerodev.app/use-wallets/pay-gas-for-users)
- [ERC-20 Paymasters Explained (Candide)](https://docs.candide.dev/wallet/guides/paymaster/) -[What are Paymasters? (ERC-4337)](https://www.alchemy.com/overviews/what-is-a-paymaster)

### EIP-7703 (Calldata Costs)

- [EIP-7703: Increase calldata cost](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-7703.md)
- [Impact of EIP-7703 on Rollups](https://ethereum-magicians.org/t/eip-7703-increase-calldata-cost/20564)

## Open Source Projects

### ERC-4337 reference stack

- [eth-infinitism/account-abstraction](https://github.com/eth-infinitism/account-abstraction) (EntryPoint reference implementation)
- [eth-infinitism/bundler](https://github.com/eth-infinitism/bundler) (bundler reference implementation in Python)
- [stackup-wallet/stackup-bundler](https://github.com/stackup-wallet/stackup-bundler) (Go bundler implementation)
- [Voltaire bundler](https://github.com/candidelabs/voltaire) (Rust bundler by Candide)
- [Alto bundler](https://github.com/pimlicolabs/alto) (TypeScript bundler by Pimlico)

### Smart account implementations

- [Mock aa environment](https://github.com/pimlicolabs/mock-aa-environment) (Docker containers to hold mock singleton paymaster + helpers to setup local AA environment)
- [Safe Smart Account](https://github.com/safe-global/safe-smart-account) (modular smart account, formerly Gnosis Safe)
- [Kernel (ZeroDev)](https://github.com/zerodevapp/kernel) (modular account with plugins)
- [Biconomy Smart Account](https://github.com/bcnmy/scw-contracts) (modular smart account v2)
- [SimpleAccount](https://github.com/eth-infinitism/account-abstraction/blob/develop/contracts/samples/SimpleAccount.sol) (minimal reference implementation)
- [LightAccount (Alchemy)](https://github.com/alchemyplatform/light-account) (gas-optimized account)
- [Coinbase Smart Wallet](https://github.com/coinbase/smart-wallet) (optimized for Coinbase ecosystem)

### Paymasters

- [Paymasters with Trampoline - Part I: Token Paymasters](https://paragraph.com/@erc4337official/paymasters-with-trampoline-part-i-token-paymasters)
- [Base paymaster](https://github.com/base-org/paymaster) (verifying paymaster + reference RPC flow)
- [Singleton Paymaster (Pimlico)](https://github.com/pimlicolabs/singleton-paymaster) (ERC-20 + verifying modes)
- [Candide Paymaster RPC](https://github.com/candidelabs/Candide-Paymaster-RPC) (server-side paymaster service)
- [Token Paymaster (Biconomy)](https://github.com/bcnmy/biconomy-paymasters) (ERC-20 gas payment)
- [Verifying Paymaster (Stackup)](https://github.com/stackup-wallet/contracts/blob/main/contracts/paymaster/VerifyingPaymaster.sol)

### EIP-7702 implementations

- [EIP-7702 Examples](https://github.com/ethereum/EIPs/tree/master/assets/eip-7702) (reference implementations)
- [Geth EIP-7702 Implementation](https://github.com/ethereum/go-ethereum) (check Pectra branch)
- [EIP-7702 Permissions Demo](https://7702.zerodev.app/#permissions)

### Development tools

- [Abstractionkit](https://github.com/candidelabs/abstractionkit) (A Typescript Library to easily build standard Ethereum Smart Wallets, with first class support for Safe Accounts.)
- [Trampoline](https://github.com/eth-infinitism/trampoline) (local ERC-4337 development environment)
- [userop.js](https://github.com/stackup-wallet/userop.js) (UserOperation builder library)
- [Rundler](https://github.com/alchemyplatform/rundler) (Rust bundler by Alchemy)

## Libraries

### EVM / contract development

- [Foundry](https://github.com/foundry-rs/foundry) (Solidity toolchain: forge, cast, anvil)
- [Hardhat](https://github.com/NomicFoundation/hardhat) (Solidity toolchain with extensive plugin ecosystem)
- [Remix](https://remix.ethereum.org/) (browser-based Solidity IDE)
- [Brownie](https://github.com/eth-brownie/brownie) (Python-based development framework)

### Client libraries (JS/TS)

- [viem](https://github.com/wevm/viem) (modern TypeScript Ethereum library)
  - [toAccount](https://viem.sh/docs/accounts/local/toAccount)
  - [signAuthorization](https://viem.sh/docs/eip7702/signAuthorization)
  - [Public Client](https://viem.sh/docs/clients/public)
  - [HTTP Transport](https://viem.sh/docs/clients/transports/http)
  - [Bundler Client](https://viem.sh/account-abstraction/clients/bundler#using-a-paymaster-client)
  - [Paymaster Client](https://viem.sh/account-abstraction/clients/paymaster)
  - [toSmartAccount](https://viem.sh/account-abstraction/accounts/smart/toSmartAccount#tosmartaccount) The toSmartAccount function allows you to create a Smart Account with a custom Account Implementation.
- [ethers.js](https://github.com/ethers-io/ethers.js) (complete Ethereum library)
- [web3.js](https://github.com/web3/web3.js) (Ethereum JavaScript API)

### Account abstraction libraries (JS/TS)

- [permissionless.js](https://github.com/pimlicolabs/permissionless.js) (ERC-4337 utilities on top of viem)
- [userop.js](https://github.com/stackup-wallet/userop.js) (UserOperation builder)
- [Alchemy Account Kit](https://accountkit.alchemy.com/) (complete AA SDK)
- [Biconomy SDK](https://docs.biconomy.io/sdk) (smart account SDK)
- [ZeroDev SDK](https://docs.zerodev.app/) (Kernel account SDK)
- [Privy](https://www.privy.io/) (embedded wallet with AA support)

### Account abstraction libraries (Other languages)

- [abstractionkit](https://github.com/candidelabs/abstractionkit)

### Infrastructure & services

- [Pimlico](https://www.pimlico.io/) (bundler and paymaster infrastructure)
- [Alchemy Account Abstraction](https://www.alchemy.com/account-abstraction) (bundler and gas manager)
- [Stackup](https://www.stackup.sh/) (bundler infrastructure)
- [Biconomy](https://www.biconomy.io/) (bundler and paymaster services)
- [Candide](https://www.candidewallet.com/) (bundler and paymaster services)

### Testing & simulation

- [Tenderly](https://tenderly.co/) (transaction simulation and debugging)
- [Hardhat Network](https://hardhat.org/hardhat-network/) (local Ethereum network)
- [Anvil](https://book.getfoundry.sh/anvil/) (local testnet node from Foundry)
- [Ganache](https://trufflesuite.com/ganache/) (personal Ethereum blockchain)
