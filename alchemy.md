# Alchemy Smart Account Solutions

This page provides developer-focused documentation for Alchemy's smart account infrastructure, including Modular Account V2, Account Kit, and related services.

## Overview & Concepts

### Alchemy Account Abstraction Stack

Alchemy provides a complete account abstraction infrastructure built on ERC-4337:

- **Account Kit**: Complete SDK for building smart account applications
- **Modular Account**: Gas-optimized smart account implementation with plugin architecture
- **Light Account**: Ultra gas-efficient account for simple use cases
- **Bundler Infrastructure**: High-performance bundler with global coverage
- **Gas Manager**: Paymaster service for gas sponsorship and ERC-20 gas payments
- **Signer**: Embedded wallet solution with email/social login

### Modular Account V2

Modular Account V2 is Alchemy's flagship smart account implementation, designed for maximum flexibility and gas efficiency.

#### Key Features

- **Plugin Architecture**: Extend account functionality with modular plugins
  - Validation plugins: Custom signature schemes (multisig, passkeys, session keys)
  - Execution plugins: Add new execution logic (spending limits, recurring payments)
  - Hooks: Pre/post execution hooks for custom logic
- **ERC-4337 v0.7 Compatible**: Built for the latest EntryPoint specification
- **Gas Optimized**: Heavily optimized assembly code for minimal gas costs
- **Upgradeable**: Proxy pattern allows upgrading account logic
- **Multi-Owner**: Native support for multiple owners/signers
- **Session Keys**: Temporary keys with limited permissions
- **Batch Execution**: Execute multiple operations in a single transaction

#### Architecture

```
┌─────────────────────────────────────┐
│      Modular Account (Proxy)        │
├─────────────────────────────────────┤
│  Validation Plugins                 │
│  - EOA Validation                   │
│  - Multisig Validation              │
│  - Passkey Validation               │
│  - Session Key Validation           │
├─────────────────────────────────────┤
│  Execution Plugins                  │
│  - Token Transfer                   │
│  - NFT Management                   │
│  - DeFi Interactions                │
├─────────────────────────────────────┤
│  Hooks                              │
│  - Pre-execution checks             │
│  - Post-execution logging           │
└─────────────────────────────────────┘
```

#### Plugin System

**Validation Plugins** control how transactions are authorized:

- Implement `IValidationPlugin` interface
- Called during `validateUserOp` phase
- Can enforce custom signature schemes
- Examples: multisig, passkeys, WebAuthn, social recovery

**Execution Plugins** add new capabilities:

- Implement `IExecutionPlugin` interface
- Add new functions to the account
- Can maintain their own storage
- Examples: spending limits, recurring payments, automated trading

## Getting Started

### Installation

```bash
npm install @alchemy/aa-core @alchemy/aa-accounts @alchemy/aa-alchemy
# or
yarn add @alchemy/aa-core @alchemy/aa-accounts @alchemy/aa-alchemy
```

- [Introducing Modular Account V2](https://www.alchemy.com/docs/wallets/smart-contracts/modular-account-v2/overview)

### Quick Start: Create a Modular Account

```typescript
import { createModularAccountV2Client } from "@account-kit/smart-contracts";
import { sepolia, alchemy } from "@account-kit/infra";

const transport = alchemy({
  apiKey: "YOUR_API_KEY", // use your Alchemy app api key here
});
const client = await createModularAccountV2Client({
  mode: "7702",
  chain: sepolia,
  transport: transport,
  signer: yourSigner,
  policyId: "YOUR_POLICY_ID",
});

// Send a transaction
const hash = await client.sendUserOperation({
  uo: {
    target: "0x...",
    data: "0x...",
    value: 0n,
  },
});
```

### Quick Start: Create a Modular Account with webhook Data

```typescript
import { createModularAccountV2Client } from "@account-kit/smart-contracts";
import {
  sepolia,
  alchemy,
  alchemyFeeEstimator,
  alchemyGasAndPaymasterAndDataMiddleware,
} from "@account-kit/infra";

const transport = alchemy({
  apiKey: "YOUR_API_KEY", // use your Alchemy app api key here
});
const client = await createModularAccountV2Client({
  mode: "7702",
  chain: sepolia,
  transport: transport,
  signer: yourSigner,
  feeEstimator: alchemyFeeEstimator(transport),
  ...alchemyGasAndPaymasterAndDataMiddleware({
    policyId: "YOUR_POLICY_ID",
    transport: transport,
    webhookData: "YOUR_WEBHOOK_DATA",
  }),
});

const uoStruct = await accountClient.buildUserOperation({
  uo: {
    target: USDT_ADDRESS,
    data: transferData,
    value: 0n,
  },
});
const request = await accountClient.signUserOperation({ uoStruct });

const entryPointAddress = accountClient.account.getEntryPoint().address;
const hash = await accountClient.sendRawUserOperation(
  request,
  entryPointAddress,
);
```

### Quick Start: Install a Plugin

```typescript
import { installPlugin } from "@alchemy/aa-accounts";

// Install session key plugin
const hash = await installPlugin(client, {
  pluginAddress: "0xSessionKeyPluginAddress",
  pluginInitData: encodePluginData({
    sessionKey: "0x...",
    permissions: {
      allowedTargets: ["0x..."],
      allowedFunctions: ["0x..."],
      spendingLimit: parseEther("1"),
    },
  }),
});
```

## Webhooks Overview

[Webhooks Quickstart](https://www.alchemy.com/docs/reference/notify-api-quickstart)
[Address Activity Webhook](https://www.alchemy.com/docs/reference/address-activity-webhook)

- [Add and remove webhook addresses](https://www.alchemy.com/docs/data/webhooks/webhooks-api-endpoints/notify-api-endpoints/update-webhook-addresses)
- [Get all addresses for an Address Activity webhook](https://www.alchemy.com/docs/data/webhooks/webhooks-api-endpoints/notify-api-endpoints/webhook-addresses)
- [alchemy_getAssetTransfers](https://www.alchemy.com/docs/data/transfers-api/transfers-endpoints/alchemy-get-asset-transfers)

## Official Documentation

- [Introducing Modular Account V2](https://www.alchemy.com/docs/wallets/smart-contracts/modular-account-v2/overview)
- [Gas Manager Documentation](https://www.alchemy.com/docs/wallets/low-level-infra/gas-manager/policy-management/api-endpoints)
- [Alchemy Signer Documentation](https://www.alchemy.com/docs/wallets/reference/account-kit/signer/classes/AlchemyServerSigner)
