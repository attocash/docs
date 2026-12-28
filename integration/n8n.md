---
title: Atto n8n Setup — Machine-to-Machine Payment Workflows
sidebar_label: n8n
description: Install the verified Atto community node in n8n Cloud or self-hosted n8n. Read an account, listen for incoming payments, and receive funds with a dedicated wallet.
sidebar_position: 3
---

# Set up Atto in n8n {#atto-for-n8n}

Connect payments to a workflow: read an account, start a process when a payment arrives, or send funds as a workflow step. The package provides an **Atto** action node and an **Atto Trigger** node for live network events.

For capabilities and workflow examples, see [Atto payment workflows for n8n](/build/n8n).

## Install from the n8n editor

Atto maintains the [Atto community node](https://n8n.io/integrations/atto/), and n8n has verified it. An instance owner or admin can install it on n8n Cloud or a self-hosted instance with verified community nodes enabled.

1. In the workflow editor, select **+** to open the nodes panel and search for **Atto**.
2. Under **More from the community**, select **Atto** with the verified badge and choose **Install**.
3. Any member of the instance can now add **Atto** or **Atto Trigger** to a workflow.

If the verified node is missing on n8n Cloud, check **Verified community nodes** in the Cloud console's **Instance settings**. See [n8n's verified-node installation guide](https://docs.n8n.io/integrations/community-nodes/installation-and-management/install-verified-community-nodes).

## Install on self-hosted n8n

The self-hosted runtime must meet both n8n's requirements and the [Atto package's minimum](https://www.npmjs.com/package/@attocash/n8n-nodes-atto) of Node.js 22.22.0. On an instance that permits package installation, an owner or admin can also install by package name.

1. Open **Settings > Community Nodes** and select **Install**.
2. Enter `@attocash/n8n-nodes-atto`.
3. Review and accept the community-node warning, then install.

Restart n8n if the nodes do not appear in the picker. See the [package installation reference](https://github.com/attocash/integrations-n8n#installation).

## Read an account without a wallet secret

After installing the Atto node, try the [read-only account workflow](https://github.com/attocash/integrations-n8n/blob/0b4465824e22708a1e4e8ed366b5c6f3d9f34415/examples/read-account.json) from Atto node release `0.5.0`:

1. On GitHub, choose **Download raw file** to save `read-account.json`.
2. In the n8n workflow menu, choose **Import → From file** (or **Import from File**, depending on your version) and select the JSON. If n8n offers to connect its MCP connector, choose **Skip**; this workflow does not use it.
3. Create the URL-only **Atto API** credential described below and select it in **Read Atto Account**. The workflow uses the public Atto Genesis address and has no saved credential. Run it once and expect `found: true`.

To build the lookup manually:

1. Create an **Atto API** credential. For the public LIVE service, use `https://gatekeeper.live.application.atto.cash` as **Node Base URL**. Leave **Wallet Secret** and **API Key** blank.
2. Add a **Manual Trigger**, then connect an **Atto** node and select that credential.
3. Select resource **Account**, operation **Get**, and enter a public Atto address in **Address**. Use your wallet's public address or one from the [explorer](/explorer).
4. Execute the node to read the account's balance, representative, height, and frontier. An account that is not open returns `found: false`.

This operation does not sign or publish anything. The credential test checks the Node endpoint only; it does not validate signing material or the Worker service.

## Check whether a particular payment is pending

A sender gives you a Send hash, but **Account > Get** shows the old balance. You can check for that payment without a wallet secret or a running trigger.

1. Connect a **Manual Trigger** to an **Atto** node with the same URL-only credential. Select **Receivable > Get**.
2. Set **Address Source** to **Manual Addresses**. Enter the recipient's public address in **Addresses**. Leave **Minimum Amount** at `1` and **Minimum Amount Unit** at **Raw**.
3. Execute the node. Match all 64 hexadecimal digits of the Send hash against each item's `hash`. Ignore letter case (`a` and `A` match). Check `address` for the recipient, `fromAddress` for the sender and `amount.raw` for the amount in raw units. Two payments of the same amount can have different hashes.

A match means the payment was pending when the node reported it. **Get** leaves it pending. The **Receivable > Receive** action below signs and publishes a transaction to credit it.

The default **Max Items** is 25 and **Timeout** is 5,000 milliseconds. If you hit the item limit, raise it and run **Get** again. An empty result or a missing hash alone cannot tell you whether the payment already cleared.

## Start a workflow from an incoming payment

Add **Atto Trigger** and select event **Receivable**. Choose **Manual Addresses** for **Address Source**, then enter the public address in **Addresses**. This configuration can use the same credential with no wallet secret.

Run the trigger in test mode or activate the workflow to listen for live receivable events. The trigger uses the Node's streaming endpoints and reconnects when a stream closes. You can import the [receivable-trigger example](https://github.com/attocash/integrations-n8n/blob/main/examples/receivable-trigger.json); select your own credential and switch its **Address Source** to **Manual Addresses** to use it without a wallet secret.

When the trigger reconnects, the node can emit the same incoming Send again if it is still pending. If the workflow fulfills an order or must act only once per payment, use `{{ $json.hash }}` on the trigger output as a durable idempotency key. Keep that Send hash for later steps, since the Receive transaction has its own hash.

A receivable is an incoming payment waiting to be received by its destination account. The trigger only reports it. To receive funds, connect an **Atto** node using **Receivable > Receive**, with signing credentials for that destination. This step publishes a receive transaction, or opens the account for its first payment. See the [incoming-to-receive example](https://github.com/attocash/integrations-n8n/blob/main/examples/incoming-to-receive.json).

## Enable signing only where it is needed

Sending, receiving, and changing representatives need:

- **Worker Base URL**, alongside the Node URL. The public LIVE default for both is `https://gatekeeper.live.application.atto.cash`.
- **Wallet Secret Type** and **Wallet Secret** in an Atto API credential: a 24-word Atto mnemonic or a compatible private key.
- The correct **Key Index** for mnemonic-derived accounts; it defaults to `0`.

To send, choose **Transaction > Send** and set **Destination Address**, **Amount**, and **Amount Unit**. Executing this operation signs and publishes a real payment.

:::warning Workflow credentials grant signing access
N8N does not use the CLI/MCP profile or inherit its spending caps and terminal approvals. A workflow with signing credentials can submit transactions when it runs. Use a dedicated wallet, restrict credential and workflow access, and design any approval and spending checks in the workflow itself.
:::

Keep wallet secrets in N8N's encrypted credentials, not chat, exported workflow JSON, or ordinary node parameters. Review execution-data retention before using real funds. The [security and operation reference](https://github.com/attocash/integrations-n8n/blob/main/USAGE.md) covers credential use and node behavior.

## Machine-to-machine payment workflow {#machine-to-machine-payment-workflow}

Use the maintained [incoming-to-receive workflow](https://github.com/attocash/integrations-n8n/blob/main/examples/incoming-to-receive.json) to turn an incoming payment into spendable funds. It connects **Atto Trigger > Receivable** to **Atto > Receivable > Receive**. The trigger watches the address derived from your credential; the action signs and publishes a Receive transaction, or an Open transaction for an unopened account.

1. Download the example JSON and import it into N8N.
2. Select your own dedicated **Atto API** signing credential in **both nodes**. The exported credential named `Atto Local`, with ID `1`, is a placeholder.
3. Check the credential's **Wallet Secret Type**, **Wallet Secret**, and **Key Index** against your intended receiving address. Use Node and Worker URLs for the same network. For LIVE, both public URLs are `https://gatekeeper.live.application.atto.cash`.
4. Keep the trigger's **Address Source** set to **Credentials** and the action's **Secret Source** set to **Credentials**. Review both nodes and their signing access before running the workflow.
5. When ready to test it yourself, start the trigger in test mode and send a small payment from another wallet on that network. Inspect the trigger item, then the receive action's output. Confirm the receiving account with **Account > Get**.

The trigger item includes the incoming Send's `hash`, recipient `address`, `fromAddress`, and `amount`. The receive action returns `status: "received"`, its own transaction `hash`, the receiving `address`, `amount`, and `height`. Keep the incoming and receive hashes distinct. **Account > Get** should report `found: true` and a balance that includes the received amount. An unopened account becomes open after its first successful receive.

The action processes each supplied receivable item. A run with several input items can publish several Receive/Open transactions; the action does not drain other pending funds automatically.

For a paid service, add your own quoting, payment verification, order matching, and result delivery as described in the [agent payment guide](/docs/integration/agent-payments#connect-the-payment-to-an-api-result). Only start the purchased work after checking the payment against the intended order. N8N signing credentials grant the workflow access to this wallet and do not inherit CLI/MCP spending limits.

## Next steps

- [Agent payments](/agent-payments) introduces the tools and their roles.
- [How agents pay for APIs](/docs/integration/agent-payments) explains payment verification, order matching, and result delivery.
- [Compare agent payment networks](/blog/payments-for-ai-agents-compared) for costs, funding, and confirmation guarantees.
- [Build with Atto](/docs/integration) to compare integration options.
- [MCP](/docs/integration/mcp) for agent access, or [CLI](/docs/integration/cli) for terminal payments.
- [N8N source and examples](https://github.com/attocash/integrations-n8n) for the full operation list and importable workflows.
