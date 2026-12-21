---
title: Atto MCP Setup — Connect a Wallet and Approve Access
sidebar_label: MCP
description: Connect an AI assistant to Atto. Start read-only, then approve bounded spending in your own terminal.
sidebar_position: 1
---

# Set up Atto MCP {#atto-mcp}

Give an MCP-compatible assistant access to balances, payment history, and live events. When you want it to pay for a service or complete a purchase, you can approve a spending allowance without putting a recovery phrase in the conversation.

For capabilities and the approval flow before setup, see the [Atto MCP overview](/build/mcp).

## Before you begin

You need Node.js 24.15.0 or newer, an MCP client that supports local stdio servers, and an accessible OS password store. The current package is in beta; use the latest Node.js 24.x release. See the [package requirements](https://www.npmjs.com/package/@attocash/mcp).

macOS uses Keychain. On Windows, the wallet uses Credential Manager and needs the [Microsoft Visual C++ v14 Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-supported-redistributable-version) for your Node.js architecture. Run `node -p "process.arch"` to check which download to use. On Linux, install `secret-tool` and use an unlocked Secret Service provider, such as GNOME Keyring or KWallet, in your desktop D-Bus session. Start the MCP client as the same OS user with access to that session.

## Connect with read-only access

Run setup in your own interactive terminal:

```sh
npx --yes @attocash/mcp@latest setup
```

1. Choose **Dedicated MCP wallet (default)** for a separate agent wallet.
2. Create or import the wallet in the terminal and choose **read-only** access.
3. Save any recovery phrase privately, offline. Never paste it into an agent conversation or client configuration.
4. Add the server to your client's MCP settings using the `mcpServers` configuration printed by setup. If your client uses a different configuration format, keep the same `command` and `args`, including `--data-dir` and its absolute path.
5. Restart or reconnect the client. It starts the server; the setup terminal does not need to stay open.

The `--yes` option accepts npm's package-install prompt only. It does not approve wallet creation or spending.

For a first read-only action, ask:

> Show my wallet status, balances, and current access and spending limits. Do not change anything.

The corresponding tools are `wallet_status`, `balances_get`, and `limits_get`. If something cannot connect, ask for the `doctor` report.

Read-only access supports queries, personal labels, watches, and limit proposals. By itself, it cannot send or receive funds, change representatives, or configure the wallet.

## Share a CLI wallet

Setup also offers **Existing CLI wallet**. Both interfaces must select the same absolute directory to share funds, payment request IDs, history, and spending limits. Check the CLI's directory with `atto wallet status`, then preserve the directory in the generated MCP configuration.

Omitting `--data-dir` selects the dedicated MCP wallet, not the CLI's default wallet. [Set up the CLI](/docs/integration/cli) if you also want direct terminal access.

## Receive without granting spending access

A watch reports incoming payments. To let MCP receive funds into one account without allowing it to send, [install the Atto CLI](/docs/integration/cli#install) and use the same `--data-dir` as your MCP client. These examples use version 1.7.0 of both packages.

Replace the path with your wallet's absolute directory and `0` with the saved account index. In your own terminal, check the wallet, network, index, and address before confirming the grant.

```sh
atto --data-dir "/absolute/path/to/wallet" wallet receive grant 0
atto --data-dir "/absolute/path/to/wallet" wallet receive status
```

Look for the index under **Explicit receive grants** in the CLI output. In your MCP client, `wallet_status` lists the same indexes in `receiveIndexes` for the current network.

The grant allows `receive` and `receive_all` for that index, including opening the account with its configured representative. For automatic receiving, keep MCP connected, activate the address, and enable `autoReceive`. Payments below the configured minimum stay pending.

To remove the grant, run `revoke` with the same directory, network, and index.

```sh
atto --data-dir "/absolute/path/to/wallet" wallet receive revoke 0
```

Revoking this grant leaves any existing spending access in place, including its permission to receive.

## Approve a spending allowance

When you are ready to allow payments:

1. Ask the assistant to propose a per-payment cap, a rolling spending cap, and the permitted source accounts using `limits_propose`.
2. Review the proposed changes. A proposal alone grants nothing.
3. Run one of the returned `approval.commands` yourself in a local terminal, preserving its profile path, proposal ID, and shell quoting.
4. Check the wallet, network, access, amount limits, account indexes, and consolidation setting before confirming.

There is no MCP tool that approves its own proposal. Approved sending limits apply across CLI and MCP payments in the same profile. MCP spending access also permits receiving and changing representatives. Neither operation consumes the sending allowance. See the [approval reference](https://github.com/attocash/integrations/tree/main/atto-mcp#approve-access-and-limit-changes) for the full policy and approval flow.

:::warning Keep the boundary clear
MCP limits constrain these wallet tools, not arbitrary programs running as your OS user. Unrestricted shell access is a separate permission. Keep recovery material out of chat and use a dedicated wallet when you want separate funds.
:::

## Next steps

- [Make your first agent payment](/docs/integration/agent-payments) with a funded wallet, approved allowance, and recoverable request ID.
- [Compare agent payment networks](/blog/payments-for-ai-agents-compared) for costs, funding, and confirmation guarantees.
- [Build with Atto](/docs/integration) to compare integration options.
- [CLI](/docs/integration/cli) for terminal payments, or [N8N](/docs/integration/n8n) for workflows.
- [MCP source and tool reference](https://github.com/attocash/integrations/tree/main/atto-mcp) for configuration, watches, and troubleshooting.
