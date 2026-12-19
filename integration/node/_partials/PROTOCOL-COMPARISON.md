# How Atto schedules work changes without epoch blocks

Alice sends 10 ATTO to Bob. Her block says **1 January 2026, 00:00:00 UTC**. One node sees the payment
just before midnight on its own clock. Another sees it in January. Bob's node is offline until February.

Which year's proof of work should each node check? **All three use the 2026 rule for Alice's Send.**
The network and the [timestamp Alice signed][signed-time] give every node the inputs to the same
[work schedule][work]. Bob can verify the rule that applied to her payment even if he first sees it
years later.

Now suppose Alice signed a second payment spending the same money at the same time. The work rule is
just as clear for that block. Which payment should Bob trust? To answer that, an Atto node needs votes.

## What does epoch mean in Atto and Nano?

The word *epoch* comes up in three different decisions a payment system can make.

| Decision | How the node makes it | What happens when Alice pays Bob |
| --- | --- | --- |
| How much work does this Atto block need? | Read the block's signed UTC year and the schedule for its network. | Bob's receipt must be later than Alice's Send, so it cannot use an earlier year's rule. |
| Which protocol rules apply to a Nano account? | Track the account's epoch. A designated signer or an ordinary receipt can advance it. | Bob can inherit a newer epoch when he receives the payment. |
| Who can vote during a committee epoch? | In proposals such as RAI, validators agree on a checkpoint and identify the committee in their votes. | A change of committee must preserve any confirmation Bob could still receive. |

Atto uses the first mechanism. Its time-based work rule needs no account upgrade transaction.
Representatives keep voting across the year boundary, and account holders can change their delegation
throughout the year.

## When does a new work rule apply?

At 23:59:30 on 31 December, Alice's timestamp is 30 seconds ahead of the first node. It passes
the [60-second tolerance][future]. At 23:58:59.999 it would fail by one millisecond. In general,
a timestamp `X` means the node's clock read at least `X − 60 seconds` when it passed that check.
The two nodes can disagree about **when** to accept the block and still agree on **how much work**
to require.

![A Send dated midnight UTC on 1 January 2026 passes the 60-second time check from 23:59:00 on 31 December. The 2026 work rule applies throughout.](https://atto.cash/img/protocol-comparison/signed-time.svg)

The node uses [Commons 8.0.0][build] to check proof of work. On the [LIVE network][network], the
2026 threshold accepts half as many hash values as the 2025 threshold. A wallet that found a nonce
in December should check it again before signing a January block.
Even a node whose clock still reads December will reject work that falls short of the 2026 requirement.

### How the rule reaches Bob

Suppose Alice's previous block was dated December 2025. After her January Send confirms, her
[next block][ordering] must be at least one millisecond later than the Send. Bob's [Open or Receive][receive]
must be later than the Send as well as any predecessor on his own chain. When Bob spends those funds,
his next block has to be later again.

That gives Atto a simple way to carry a scheduled change across account chains. Every dependency
moves time forward. No node needs to enumerate the accounts that have crossed into the new year.

There is a limit. An unrelated account last used in 2024 can still publish a block dated 2025 in 2026.
The clock check limits future dates. A large delay can reduce [queue priority][groups], but age alone
does not invalidate the block. The schedule cannot retire an old rule everywhere at midnight.

### How Nano epoch blocks work

A [Nano epoch block][nano] can upgrade an idle account. For an existing account, a designated signer
extends the current head by one epoch. The [ledger checks][nano-ledger] the signature and work and
requires the balance and representative to stay the same. An unopened account with pending funds can
open directly at epoch v2 with zero balance and no representative. Only an owner-authorized receipt
can claim the funds.

In a [Nano ledger test][nano-test], a v2 sender pays a v1 recipient. The Send records its epoch in the
receivable. At receipt, the node [takes the higher][nano-receive] of the sender's recorded epoch and
the recipient's current epoch. The recipient stays at v1 until receipt, then advances to v2. Both systems let an ordinary
receipt carry a rule forward. Atto obtains that effect from the timestamp order it already checks.

### What Nano changed with epochs v1 and v2

- **Epoch v1** completed the transition away from legacy blocks. [Distribution][nano-v1] ran from
  October 2018 to May 2019.
- **Epoch v2** changed [work difficulty][nano-v2] in August 2020. A send or representative change
  required eight times the expected work of v1, while receiving required one eighth as much.
  The [threshold depended on the block subtype][nano-work].
- **Other changes** used other mechanisms. Voting by hash began on a [fixed date][nano-date] in 2018.
  [Final votes][nano-final] activated separately in June 2021. The [state block v2 proposal][nano-proposal] describes
  a distinct format change.

Atto can keep the work calculation simple because nodes already know the schedule and can read all
its inputs from a block. That reasoning only covers a rule the software understands. A new
[block format][version] would still need software support and a way to activate it.

### Does Atto use timestamps to pick a winner?

Alice signs two Sends at height 49, one to Bob and one to Carol. Both extend her block at height 48.
She can stamp both with the same time, or give either one the earlier time. A node checks each against
its [predecessor][previous]. If both pass, they compete in an [election][election] for Alice at height 49.

Other uses of time help explain the distinction. LeMahieu's [2021 consensus draft][pulse] models how
long a **vote** counts. Morais, Crocker and Leithardt's [Nero paper][nero] (*Algorithms*, 2023,
DOI 10.3390/a16010038) proposes a two-sided timestamp window with a voting exception.
[Section 3.5][nero-full] orders messages by timestamp and hash once participants agree on the set.
Atto can process unrelated payments in either order. The 60-second check applies to the **block**
and gives neither of Alice's candidates a vote.

## How Atto and Nano elections differ

In Atto, representatives vote with weight delegated by account holders. Only Alice can authorize
payments from her account. Even an uncontested Send goes to an election. The same is true in
[Nano V28.2][nano-release]. The description of voting only on conflicts in
[LeMahieu's original whitepaper][whitepaper] is [historical][historical].

| Question | Atto reference node | Nano V28.2 |
| --- | --- | --- |
| What competes? | Valid blocks for the same public key and height. | Alternatives at one root, usually the same previous block, or the account for an opening. |
| What time does the owner sign? | The timestamp of the block. | [State blocks][nano-block] have no timestamp. The RPC [local timestamp][nano-time] is a node observation. |
| How does a live election decide? | The leader's eligible support must reach the [local quorum][election]. Provisional votes can suffice. | The leader needs a [quorum-sized lead][nano-election] over the runner-up and at least that much final support. |
| What follows? | A [voter][voter] broadcasts a final vote after committing the winner. | The node queues the winner for [cementing][cement], recording confirmed history and dependencies. |

### How much support does a payment need?

The [Atto default][settings] is 65% of [locally observed online weight][weight] with a floor of 10 billion
ATTO. At 18 billion online, 11.7 billion in eligible votes for the leader suffices. If a representative
switches candidates, the node removes the old support immediately and excludes the switched weight
from the quorum test for five seconds. The next accepted vote triggers a new check.

Nano's [quorum delta][delta] is 67% of the greatest of current online weight, its sampled trend and the
configured minimum. Suppose that basis is 100 million XNO. A leader with 70 million final votes against
5 million for a rival has enough final support but leads by only 65 million. It falls short of the required
67 million lead. Atto tests the leader's eligible total directly. Comparing 65% with 67% alone misses both
the different bases and the different tests.

![Atto reaches quorum with 11.7B of 18B ATTO online. In the Nano example, 70M XNO in final support clears the 67M threshold, but the 65M lead falls short by 2M.](https://atto.cash/img/protocol-comparison/quorum-tests.svg)

An Atto voter can proceed to storage after one exchange of provisional votes. When Atto voters
[send][voter] or [rebroadcast][relay] votes, they send provisional votes to [voting peers][routing]
and final votes to all peers.
A historical-only node therefore normally sees final votes alone. Its [live vote check][push] and
[election][election] still allow eligible provisional votes to count if it receives them.

A Nano voter normally uses the first quorum to trigger final votes. Its [vote generator][nano-generator] checks dependencies and
[records the final choice][nano-lock] so it will refuse to sign a different final choice for that position.
A node receiving enough final votes directly need not have seen every earlier message.

In both protocols, a vote timestamp belongs to the representative's message. An [Atto final vote][vote]
and a [Nano final vote][nano-vote] use special marker values. Neither marker tells a merchant the time
a payment reached a node.

## How does a node catch up?

Bob starts his node in February. Its last block for Alice is at height 48. A peer advertises her
current head at 52. Bob can calculate the work requirement for any of the four missing blocks as soon
as he has it. That leaves two checks before he can rely on Alice's payment.

1. **Which history should he follow?** His node requests [signed final votes][stream] for the advertised
   head. It checks them against [local weights and quorum][head]. This path requires final votes even
   though provisional votes can suffice during a live election.
2. **Does that history fit his ledger?** The node [follows the hashes backwards][gap] toward height 48,
   then [orders staged blocks by timestamp][ordered] and [validates them forwards][bootstrap]. If Alice's
   Send and Bob's receipt are both present, the Send sorts first. A missing dependency still has to be fetched.

Nano's ascending bootstrap also [tracks missing dependencies][ascending]. It starts with
[bundled representative weights][bundled] until the local ledger reaches a configured block count.
In Atto, the timestamps help Bob put the blocks in order. He still needs voting evidence to decide
which chain to follow.

## Atto and Nano confirmation benchmarks

Does calculating the work rule from a block make confirmation faster? The published measurements
cannot isolate that effect. They do show how quickly an Atto node processed independent account chains
in a controlled workload.

On [11 December 2026][december-run], feeless-benchmarks ran ten jobs. In each job, Atto and Nano
ran separately on the same host with one voter and fresh storage. Each of 500 accounts sent 100
payments in sequence, waiting for each to finish. All 50,000 Sends succeeded in every run
for both implementations.

Imagine sorting the 50,000 Sends in one run from fastest to slowest. The **p50** is the wait for
the 25,000th Send on that list. The **p95** is the wait for the 47,500th. At least 95% of the Sends
finished in that much time or less.

The chart shows the median of each measure across the ten runs. **Shorter bars mean shorter waits.**

![Median wait across ten one-voter runs. At p50, Atto took 265 ms and Nano 309 ms. At p95, Atto took 483 ms and Nano 497 ms.](https://atto.cash/img/protocol-comparison/paired-latency.svg)

Atto's typical wait was 44 ms shorter. At p95 the gap narrowed to 14 ms, and each implementation
had the lower p95 in five of the ten pairs.

The table shows the median and the full range in parentheses. The
[per-run results (CSV)](https://atto.cash/data/feeless-benchmarks-48883996079.csv)
preserve the unrounded measurements from the job logs.

| Measurement | Atto | Nano V28.2 |
| --- | --- | --- |
| Median latency (p50) | 265 ms (222–426) | 309 ms (224–487) |
| Longer waits (p95) | 483 ms (394–807) | 497 ms (405–1,011) |
| Average completed Sends per second | 1,723 (1,065–2,095) | 1,473 (926–1,980) |

Atto completed more Sends per second at the median. The ranges overlap for all three measures.

The [runner][benchmark-image] pulled Atto's `live` image and ran it on the [local network][benchmark-profile]
(`SPRING_PROFILES_ACTIVE=local`). The [package registry][live-package] associated that tag with v1.40.
The run's image manifests have expired, so the exact image digest cannot be verified. The repository's
[earlier results][bench] and [saved manifests][samples] cover Atto 1.38.

The [timer][method] started after signing and proof of work. Atto used MySQL and returned the matching
transaction from `POST /transactions/stream`. Nano used LMDB on its development network and required both
the RPC result and a matching WebSocket event after the ledger recorded confirmation. The runner also encoded
Nano's RPC request inside the timed interval and prepared Atto's request beforehand.

The [Nano fixtures][fixtures] used epoch 0. A single voter also removes the wait for geographically
distributed representatives. The results describe these versions, workloads and completion signals.
They cannot establish either public network's capacity or predict the latency of Bob's next payment.

## What happens when Atto voting weight changes?

While representatives vote on Alice's payment, Dana moves her delegation from representative R to S.
Dana's account has no transfer linking it to Alice's. Even if Dana's Change has an earlier timestamp,
a node processing Alice's Send has no way to tell from that Send whether Dana made the change.

Atto [publishes account changes after commit][save]. The [weight calculator][weight] then applies
the new delegation. One node may have applied Dana's change while another still counts her balance
toward R. Their clocks can agree to the millisecond. They can verify the same [signed vote][vote] from
R and assign it different weight.

### What can we learn from Nano's voting model?

Piotr Wójcik's [TLA+ model][model] of a Nano v29 development revision illustrates two questions to ask
about Atto. Can a payment stall when honest voters disagree? Can changing delegations affect which
payment reaches quorum?

In the model, [split final votes][split] can stall an election. In a separate [redelegation example][moving]
with quorum 67 out of 100, moving 34 units allows conflicting decisions. Those numbers belong to that
model. Nano can [update ledger weights][nano-weights] before cementing. Atto updates weights after
commit and tests eligible support for the leader directly.

For Atto, consider the earlier example with 18 billion ATTO online. If two nodes count the same fixed
pool with identical weights, any two groups with 11.7 billion each must overlap by at least 5.4 billion.
If Dana's balance counts toward R at one node and S at the other, we can no longer assume that a given
representative carries the same weight in both tallies. The overlap calculation alone cannot settle
which payment Bob should accept.

![With identical fixed weights, two groups of 11.7B ATTO at opposite ends of an 18B pool still share 5.4B ATTO.](https://atto.cash/img/protocol-comparison/weight-overlap.svg)

### What would a shared voting checkpoint change for Atto?

Suppose enough representatives have signed votes for Bob's payment, but some messages are still in
transit when voting power changes hands. How should the next voters know which earlier votes to honor?
[FastPay, section 8][fastpay] raises this problem. [Sui Lutris, section 4.2][lutris] pauses its fast
payment path for the last step of a committee change.

In the preprint [Validator Changes and Equivocation Tolerance for Payments][rai], Rui Morais proposes
binding votes to a committee and preserving evidence of pending confirmations in a shared checkpoint.
In the [RAI manuscript][rai-draft], the model and prototype give each member of an authenticated
committee one vote. The [supplement][rai-supplement] sketches how weighted voting might work, but
the model checks and experiments use equal weights. Neither Nano V28.2 nor [Atto Node v1.40][atto-release]
uses this handover.

Atto lets Dana change representatives without waiting for a committee boundary. If every node took
a snapshot at midnight, one might record her balance under R and another under S. A shared checkpoint
would have to settle which delegation counts. Votes would have to identify that checkpoint, and a
transition rule would have to protect payments that could still confirm under the previous weights.
The RAI paper gives no safety proof for Atto's continuously changing, balance-weighted votes.

### What Bob can verify in Atto today

The [Atto security notes][security] describe two ways a tally can differ. Nodes may disagree about
which representative holds Dana's voting weight (SEC-L001). Even after a node commits her change,
it may update the weights late, out of order or only partially before counting votes (SEC-L002).
Controlled examples produced opposing local quorum decisions. They did not establish simultaneous
conflicting network finality or how often this could happen on the live network.

Bob's node can always recalculate the work threshold for Alice's midnight Send from that block and
the network schedule. To verify the payment itself, Bob checks the confirmed Send's hash, destination
and amount against his order. He can do that while the funds are still receivable. His wallet must
then confirm an Open or Receive before spending them.

**Bob's receipt names Alice's Send. Alice's Send says nothing about Dana's delegation.** That is why
Atto can carry a scheduled work rule forward through the payment itself, while the weight of R's vote
depends on which changes to Dana's separate chain each node has processed.

See [how Atto nodes confirm payments](https://atto.cash/docs/integration/node/how-it-works) for the full
validation path and the checks a wallet can make before retrying a payment.

[build]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/build.gradle.kts#L56-L63
[atto-release]: https://github.com/attocash/node/releases/tag/v1.40
[nano-release]: https://github.com/nanocurrency/nano-node/releases/tag/V28.2
[election]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/election/Election.kt
[weight]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/vote/weight/VoteWeighter.kt
[settings]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/resources/application.yaml
[vote]: https://github.com/attocash/commons/blob/979b0103a6c8b554848be5fbd271fc88037e7df7/commons-core/src/commonMain/kotlin/cash/atto/commons/AttoVote.kt
[save]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/account/AccountService.kt#L160-L195
[voter]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/election/ElectionVoter.kt
[routing]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/network/NetworkMessage.kt#L43-L64
[relay]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/vote/VoteRebroadcaster.kt#L96-L125
[push]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/protocol/AttoVotePush.kt#L13-L20
[receive]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/transaction/validation/validator/ReceiveValidator.kt
[work]: https://github.com/attocash/commons/blob/979b0103a6c8b554848be5fbd271fc88037e7df7/commons-core/src/commonMain/kotlin/cash/atto/commons/AttoWork.kt
[december-run]: https://github.com/rotilho/feeless-benchmarks/actions/runs/48883996079
[benchmark-image]: https://github.com/rotilho/feeless-benchmarks/blob/2cc9ea196d05b13e67ed16ae0e40648f4f839cc1/benchmark-atto/src/main/kotlin/dev/feeless/benchmarks/atto/AttoNodeSpec.kt#L128
[benchmark-profile]: https://github.com/rotilho/feeless-benchmarks/blob/2cc9ea196d05b13e67ed16ae0e40648f4f839cc1/benchmark-atto/src/main/kotlin/dev/feeless/benchmarks/atto/AttoNodeSpec.kt#L65-L68
[live-package]: https://github.com/orgs/attocash/packages/container/node/1541198178?tag=1.40-live
[bench]: https://github.com/rotilho/feeless-benchmarks/blob/2cc9ea196d05b13e67ed16ae0e40648f4f839cc1/docs/results.md#ten-run-500-account-ranges
[samples]: https://github.com/rotilho/feeless-benchmarks/blob/2cc9ea196d05b13e67ed16ae0e40648f4f839cc1/results/common-runner/500-account-ranges.json
[method]: https://github.com/rotilho/feeless-benchmarks/blob/2cc9ea196d05b13e67ed16ae0e40648f4f839cc1/docs/methodology.md
[fixtures]: https://github.com/rotilho/feeless-benchmarks/blob/2cc9ea196d05b13e67ed16ae0e40648f4f839cc1/fixtures/README.md#L46-L52
[signed-time]: https://github.com/attocash/commons/blob/979b0103a6c8b554848be5fbd271fc88037e7df7/commons-core/src/commonMain/kotlin/cash/atto/commons/AttoBlock.kt#L284-L299
[future]: https://github.com/attocash/commons/blob/979b0103a6c8b554848be5fbd271fc88037e7df7/commons-core/src/commonMain/kotlin/cash/atto/commons/AttoBlock.kt#L130-L144
[ordering]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/transaction/validation/validator/BlockValidator.kt#L49-L63
[nano]: https://docs.nano.org/protocol-design/blocks/#epoch-blocks
[nano-ledger]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/secure/ledger.cpp#L386-L445
[nano-receive]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/secure/ledger.cpp#L319-L378
[nano-test]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/core_test/ledger.cpp#L3998-L4055
[nano-v1]: https://github.com/nanocurrency/nano-docs/blob/f81289d2f4edcce4f58b2144d4e9e36c338ac1ee/docs/releases/network-upgrades.md#L130-L141
[nano-v2]: https://github.com/nanocurrency/nano-docs/blob/f81289d2f4edcce4f58b2144d4e9e36c338ac1ee/docs/releases/network-upgrades.md#L63-L80
[nano-final]: https://github.com/nanocurrency/nano-docs/blob/f81289d2f4edcce4f58b2144d4e9e36c338ac1ee/docs/releases/network-upgrades.md#L48-L61
[nano-work]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/lib/constants.cpp#L101-L119
[nano-proposal]: https://github.com/nanocurrency/roadmap/issues/11
[nano-date]: https://github.com/nanocurrency/nano-docs/blob/f81289d2f4edcce4f58b2144d4e9e36c338ac1ee/docs/releases/network-upgrades.md#L147-L154
[whitepaper]: https://content.nano.org/whitepaper/Nano_Whitepaper_en.pdf
[historical]: https://github.com/nanocurrency/nano-whitepaper
[nano-block]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/lib/blocks.cpp#L1366-L1375
[nano-time]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/node/json_handler.cpp#L1156-L1162
[nano-election]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/node/election.cpp#L387-L487
[cement]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/secure/ledger.cpp#L991-L1066
[delta]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/node/online_reps.cpp#L261-L302
[nano-generator]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/node/vote_generator.cpp#L46-L66
[nano-lock]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/store/lmdb/final_vote.cpp#L8-L24
[nano-vote]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/secure/vote.cpp#L119-L143
[nano-weights]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/secure/ledger.cpp#L346-L365
[security]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/SECURITY.md#accepted-risks
[fastpay]: https://arxiv.org/abs/2003.11506
[pulse]: https://dl.dropboxusercontent.com/s/8ca4y7vivwpg2xg/Nano%20Consensus%20Draft%2003-21.pdf
[nero]: https://mdpi-res.com/d_attachment/algorithms/algorithms-16-00038/article_deploy/algorithms-16-00038.pdf
[lutris]: https://arxiv.org/abs/2310.18042
[nero-full]: https://mdpi-res.com/d_attachment/algorithms/algorithms-16-00038/article_deploy/algorithms-16-00038.pdf#page=7
[model]: https://github.com/pwojcikdev/nano-consensus/blob/45ab3cbf9ef90de86fd17cc2b54c94337aecc61b/README.md
[split]: https://github.com/pwojcikdev/nano-consensus/blob/45ab3cbf9ef90de86fd17cc2b54c94337aecc61b/FINDINGS.md#honest-voters-can-split-their-final-votes
[moving]: https://github.com/pwojcikdev/nano-consensus/blob/45ab3cbf9ef90de86fd17cc2b54c94337aecc61b/FINDINGS.md#weight-that-moves-during-a-fork
[rai]: https://eprint.iacr.org/2026/3288
[rai-draft]: https://github.com/Fiono11/rsnano-node/blob/c219ab79b3fe482137dca064cbf1c58b303f6c24/RAI_LaTeX/main.pdf
[rai-supplement]: https://github.com/Fiono11/rsnano-node/blob/c219ab79b3fe482137dca064cbf1c58b303f6c24/RAI_LaTeX/supplement.pdf
[stream]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/protocol/AttoVoteStreamResponse.kt#L14-L20
[head]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/bootstrap/discovery/LastDiscoverer.kt
[gap]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/bootstrap/discovery/GapSession.kt
[ordered]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/bootstrap/unchecked/UncheckedTransactionRepository.kt#L15-L27
[bootstrap]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/bootstrap/unchecked/UncheckedTransactionProcessor.kt
[ascending]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/node/bootstrap/bootstrap_service.cpp#L306-L359
[bundled]: https://github.com/nanocurrency/nano-node/blob/0d8eea4524b8da626cbab50c286c48eae25c76a9/nano/secure/ledger.cpp#L1132-L1164
[previous]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/transaction/validation/validator/PreviousValidator.kt#L17-L32
[groups]: https://github.com/attocash/node/blob/471c73c9eeef911a2d43beaa4c776dd58affae47/src/main/kotlin/cash/atto/node/transaction/prioritization/TransactionQueue.kt
[network]: https://github.com/attocash/commons/blob/979b0103a6c8b554848be5fbd271fc88037e7df7/commons-core/src/commonMain/kotlin/cash/atto/commons/AttoNetwork.kt#L17-L37
[version]: https://github.com/attocash/commons/blob/979b0103a6c8b554848be5fbd271fc88037e7df7/commons-core/src/commonMain/kotlin/cash/atto/commons/AttoBlock.kt#L20
