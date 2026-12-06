---
title: "Example: BSC v1.7.8 recommended upgrade"
---

<!-- SuperIntern keeps this page up to date automatically. To change an announcement, edit it in the SuperIntern review queue — edits made directly to this file are replaced on the next update. -->

# Example: BSC v1.7.8 recommended upgrade

**Client:** BSC · **Version:** v1.7.8 · **Type:** Release

- Mainnet activation: **2026-12-10 02:30 UTC** (<span data-si-countdown="2026-12-10T02:30:00+00:00"></span>)
- Testnet activation: **2026-12-03 02:30 UTC**

!!! note "Example announcement"
    This is an example entry from the SuperIntern test environment, used to show how a broadcast announcement lands on this page. It is not a real BNB Chain release.

BSC v1.7.8 is a recommended upgrade for all BSC node operators. It reduces block import latency during peak load and fixes an issue where some full nodes could stall briefly after a peer disconnect.

## Timeline

| Network | Activation (UTC) |
|---|---|
| Testnet | 2026-12-03 02:30 |
| Mainnet | 2026-12-10 02:30 |

## Who needs to act

- **Validators and full-node operators:** upgrade to v1.7.8 before the mainnet activation time. The upgrade is recommended, not mandatory — v1.7.7 nodes keep following the chain.
- **RPC providers:** upgrade during your normal maintenance window this week.
- **Wallets, dApps and token holders:** no action needed.

## How to upgrade

1. Download the v1.7.8 binary for your platform, or pull the matching Docker image.
2. Stop your node, replace the binary and restart it with your existing configuration.
3. Confirm the node reports `v1.7.8` and is syncing new blocks.
