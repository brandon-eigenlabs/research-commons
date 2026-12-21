# Can a public chain settle the retirement of a bare controller?

**Alternative B for [#345](https://github.com/research-common/research-commons/issues/345).
Design only. Mutually exclusive with [Alternative A, the reader pin](https://github.com/research-common/research-commons/pull/346).**
Choose at most one proposal. A uses an independently authenticated decision about a
particular handoff. B uses the first valid terminal declaration in a specified public
chain. Neither result can override the other or serve as its fallback. The existing
[claims model](DESIGN-notes-claims-model.md) remains the baseline in both discussions.

## 1. What would change?

Today a reader intersects every in-force revocation of a bare key K (§4.1).
Even after K signs a hard revocation preserving its handoff to an identity, another
holder can sign a stricter revocation. Both verify. The second can remove the
handoff approval and leave all dependent editions contested. Separately, an old
branch can attract a disputed approval that blocks verification ([L-23](KNOWN-LIMITS.md)).
No bytes need be erased in either case.

**Proposal for discussion.** Let K make one irreversible choice of exactly which
signed history to keep. Make that choice publicly discoverable and verifiable
without an appointed witness, a trusted registry operator or a standing service
run by Commons. Any party can relay the signed declaration. Only the key can
authorize it. Once settled, the chain selects a single declaration for K. A later
holder cannot narrow the selected history, widen it or revive K in this profile.

This is a stronger use of a chain than [Bitcoin time](DESIGN-notes-bitcoin-time.md).
An ordinary timestamp bounds when something existed. Here the reader relies on
consensus to decide which of two validly signed instructions takes effect.
[Claims §§1.1 and 3](DESIGN-notes-claims-model.md) explicitly decline global order
and reserve time for priority (I10). Even though K signs the instruction, ordering
it can change which controller has authority. Treat this as a proposed exception
requiring maintainer agreement. Keep it out of default verification. Rejecting
both alternatives is a legitimate outcome.

### A concrete history

| Event | Result under B once the owner's record settles |
|---|---|
| K controls G through E2 and approves H, installing identity I. A is K's approval statement for H. | Replay must show that the old rule authorized H. |
| I approves S. K signs a terminal declaration keeping the history through A. A relayer publishes it at chain position P. | After settlement the retirement is effective at P. S continues under I's live rules. |
| A copy of K signs a revocation keeping nothing or proposes an edition on E2. | Show both as excluded. Neither contributes authority or doubt in this view. |
| The holder backdates a statement to before P or publishes a second terminal declaration. | Same result. The retained set was fixed by the first declaration. |
| An eligible delegate of I is subsequently cut. | Apply the cut normally. S can still lose authorization independently of K. |

**If the thief wins first, the guarantee reverses.** A thief can seal an empty
history or a rival handoff. There is no owner override, administrator or recovery
by voting. The security assumption is that the owner controls K until the intended
record settles and has checked the winning bytes. Submission to a mempool gives
no guarantee. Censorship, reordering and a compromise during the wait matter.
This is planned retirement, not a way to recover a key already shared with a thief.

## 2. The rule a reader selects

An explicit, versioned profile fixes **one** network, starting point, encoding,
validation rules and settlement policy. Bitcoin and Ethereum below are competing
implementations of B. Select one before use. Never compare a Bitcoin height with
an Ethereum timestamp or accept whichever proof a peer supplies. Independently
configured readers using different profiles might disagree. Report the profile
and the exact chain reference. A future genesis could name a profile. A collection
that already exists cannot force a reader to adopt one through a new message from K.

Use the key's canonical algorithm and public signer as the unique lookup key
within that profile. Do **not** index separately by inception, collection, grant,
nonce or proposed successor. A rival sequence-zero line must not create a second
slot. This retires the key across all of its bare controller roles under B.
An owner sharing a key between collections cannot retire it for just one. Review
all affected roles before release. Never give this operation an innocuous rotation
label in a signing device.

The first implementation would answer a specific question about **bare collection
authority**. Retirement makes every new use of K in that capacity inert. It does
not prevent signing, erase bytes, change other readers or automatically close any
identity grant. Use independent keys for the successor and cut existing grants.
Extending retirement to authorship, observation, tasks, identity roots or recovery
keys would require a separate review of their rules. A global key switch affecting
those uses is outside this initial proposal.

## 3. One self-contained terminal instruction

The record is a new, explicitly signed operation. Do not turn an old revocation
into an irrevocable instruction merely because someone put it on a chain.
The following is the information to bind, not a final byte encoding.

| Signed field | Purpose |
|---|---|
| Operation, version and chain domain | Distinguish permanent retirement from ordinary revocation. Bind the network genesis, profile and activation point, and the registry address and code identity where applicable. |
| K | Exact Commons signer and algorithm. Verify using the Commons acceptance rules. |
| D | Exact inception id of the retained key log. |
| L or `none` | Last retained **statement id**, inclusive, or the explicit decision to retain no authority. Never an edition id, sequence number or date. |
| M | Commitment to the complete canonical **signed** history through L, or the defined empty value for `none`. |
| R | Digest of the complete signed hard revocation for ordinary readers, with the same K and cutoff. |

K signs all these fields in a distinct domain, including the irreversible action.
The carrier must authenticate the instruction without fetching a Commons file.
For example, the owner can prepare an ordinary hard revocation R after its final
approval A, with L = A, and authorize the chain record in the same reviewed
ceremony before releasing either. R is outside M. The terminal signature is
detached, so no step needs an `anchors` line from an already retired key.
An existing `revoke --last-good` invocation alone does not create a terminal declaration.
Publish R for ordinary readers, whose intersection rule remains in effect.

For a nonempty history, M commits to a domain-separated canonical manifest of
pairs (statement id, digest of canonical envelope including signature), sorted by
id and duplicate-free. Include exactly L and every same-key ancestor reached by
`prev` and `merges` back to D. The [ordinary id](DESIGN-notes-wire-format.md)
excludes the signature, so a commitment to ids alone would permit signing a
previously committed payload after retirement. Validate all signatures, links,
genesis and approval rules on replay. Check R's signature, cutoff, ancestry and
consistency with the retained set. For `none`, no branch survives, even if another
inception is presented.

**Separate deciding the slot from replay.** A record qualifies for the slot
only by its complete on-chain encoding, domain, field shape and valid K signature.
Invalid signatures and other domains cannot consume the slot. A qualifying record
is terminal even if the signer chose an unavailable or inconsistent manifest.
Then K is retired, but the claimed history cannot be certified. Never skip to
a later record because a peer withheld the first one's supporting files. In
particular, a bare hash of an unpublished authorization is insufficient to
reserve a key. A broken ceremony can be irreversible.

## 4. What proves which instruction won?

### Bitcoin: scan for a marker, once for all keys

Use a full scan as the reference design. There is a useful precedent in
[Open Assets colored coins](https://github.com/OpenAssets/open-assets-protocol/blob/master/specification.mediawiki#marker-output):
a recognizable marker output identifies a transaction for a second set of
rules. [Omni Class C](https://github.com/OmniLayer/spec/blob/master/OmniSpecification.adoc)
also carries a tagged payload. Our reader need not trace colored balances or
resolve prior outputs. Each retirement can be checked from one output.

#### Where does the scan start?

**Fix activation height F in the profile.** Define records below F as ineligible
for all keys. A reader can therefore start at F, inclusive, even for a Commons
key created years earlier. This is a new operation. No ordinary revocation
before F is automatically a terminal declaration. F must be fixed before
activation and shared by all implementations, never supplied by the person
presenting a retirement. Domain separation binds F and the network genesis.
A later software release cannot restart scanning at a more convenient F and
thereby reopen retired slots.

There is no trusted birthday for a bare K. In `9acf9885`,
[`key new`](../internal/cli/cmd_key.go) writes the key file. Sequence zero
is the first signed log entry. Its `ts` is self-declared. The separate
[`anchor stamp` command](../internal/cli/cmd_anchor_stamp.go) can commit
a log head to OpenTimestamps. A verified anchor on sequence zero supplies
an **upper bound** on the payload's existence. A scan shortcut needs a
**lower bound** on the first possible qualifying retirement. For example,
K could sign a retirement at F+10 and someone could anchor an inception
at F+100. Starting at F+100 misses the winning record. A different sequence
zero is also possible for the same K ([#100](https://github.com/research-common/research-commons/issues/100)).
No birthday setup step is needed or sufficient for this key-wide design.

A future **inception-scoped** scheme could require the inception to commit
to a recent Bitcoin block hash and require every retirement for that slot
to reference that exact inception, with an explicit minimum eligible height.
A reader starting from an independently fixed inception could skip older
blocks for that slot. A rival inception would then name another slot, losing
the key-wide guarantee. Do not apply this optimization to a bare key or
silently convert an existing collection to that scheme.

#### What is in the output?

One candidate for feasibility testing is a zero-value output with exactly
`OP_RETURN OP_PUSHDATA1 <length> <payload>`. No fragments, trailing data,
script execution or substring searches. Check each output separately.
The network domain is supplied by the fixed profile and covered by the
signature. A candidate byte budget, before freezing any tags, is:

| Payload component | Ed25519 | EIP-191 |
|---|---:|---:|
| Magic (8), version, algorithm, keep/none flag | 11 | 11 |
| Raw signer | 32 | 20 |
| D, L, M and digest of R, 32 bytes each | 128 | 128 |
| Signature | 64 | 65 |
| Total payload bytes | 235 | 224 |
| Serialized output bytes including script framing, length and value | 247 | 236 |

Use fixed empty-field encodings with the explicit `none` flag. The original
signed material still travels off chain for replay. These are output sizes,
not fees or full transaction sizes. They exceed the historical 83-byte script
policy. [Bitcoin Core 30.0](https://bitcoincore.org/en/releases/30.0/) raised
the default data-carrier limit. Relay and mining policies can differ. Test
propagation and cost before committing to the layout. Bitcoin validates the
transaction. Commons readers validate the embedded signature.

#### Reference scan and storage

1. Use a locally validated Bitcoin chain. Read every block in active-chain
   order from F, checking height, hash and parent continuity. For example,
   stream decoded raw blocks from a local node's
   [`getblock` with verbosity 0](https://bitcoincore.org/en/doc/30.0.0/rpc/blockchain/getblock/).
   Parse transaction boundaries, including witness serialization. Inspect
   output scripts only. No transaction-id lookup index is needed.
2. Walk every transaction and output in block order. Check length, magic,
   version, algorithm, field encoding and domain before expensive signature
   verification. The earliest qualifying tuple of **height, transaction
   index and output index** wins per K. Invalid earlier markers cannot
   reserve a key. Ignore transaction arrival time, miner time and mempool
   order. Deterministic handling of two outputs in one transaction matters.
3. Persist a local index from canonical signer to first valid record and
   position. Commit the block cursor (height and hash), changes and undo
   data atomically. Index all keys in one pass. Persist coverage even for
   blocks with no hits. On restart check the cursor against the validated
   chain. Rewind disconnected blocks to the common ancestor and replay.
   Rebuild if undo data is insufficient. A gap, parser failure or exhausted
   budget stops coverage before the affected block. Never skip candidates
   on overload.
4. Report a candidate as pending until the required confirmation depth.
   Recheck chainwork, settlement and freshness under the chosen policy.
   If a reorg removes the winner, invalidate its receipt and recompute.
   Expose the changed result. Bitcoin settlement is probabilistic.
5. A single-key reader may stop scanning bodies at the first valid record
   once its position and continued settlement are verified. Absence requires
   complete coverage through the stated tip. A node pruning as it goes can
   maintain the index during validation. A reader starting after pruning
   needs the missing blocks or a locally verified index covering them.

**Cost model.** For N blocks since F, initial indexing work is linear in
the bytes scanned plus signature checks for candidate markers. Updates read
only new or replaced blocks. Retain winners, coverage and rollback data,
not a second copy of all transactions. At an illustrative 144 blocks per
day, a year has 52,560 blocks. [BIP 141](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki#block-size)
bounds each block at 4,000,000 weight units, so at that count the loose
upper bounds are 210.24 GB serialized including witness and 52.56 GB for
base serialization, in decimal units. These are bounds, not measured
traffic. Raw JSON-RPC hex and protocol overhead cost extra. F bounds the
Commons scan, not the cost of independently validating Bitcoin from scratch.
Benchmark a cold scan, incremental sync, reorg replay, malformed marker
floods and disk use on commodity hardware before deciding.

A [Merkle branch](https://developer.bitcoin.org/devguide/block_chain.html)
can prove inclusion of a later record while hiding the winner. A hosted
index can supply hints. Its replies cannot establish completeness.
[BIP 158 basic filters](https://github.com/bitcoin/bips/blob/master/bip-0158.mediawiki)
omit scripts beginning with `OP_RETURN`. The existing Commons header database
alone cannot do the scan. A new reader has to verify coverage or explicitly
report that it cannot establish priority.

### Ethereum: an immutable write-once storage slot

The lookup advantage is direct: derive the slot from K at a fixed contract
address and verify its current value at a chosen finalized block. No key
birthday or historical event scan is needed. Fix the network, deployment
address, immutable code hash, storage layout and initial empty state in
the profile. A peer may supply proofs but cannot choose the registry.

A fixed contract checks the signed instruction and writes the result to the
slot for K only if empty. Anyone can pay for submission. Copying a signed
transaction's payload can only publish the same choice. Require no owner,
proxy, upgrade, reset, deletion, external verifier controlled by an operator,
or path that can overwrite a slot. Store enough data in state to recover the
decision and cutoff independent of a log indexer. A present marker must be
distinct from a valid `none` retirement. Publish the signed bytes too.

The contract must authenticate **the Commons key** before occupying its slot.
A transaction sender is not that proof. In particular our example legacy keys
are Ed25519. Require a reviewed, costed verification path matching Commons for
each supported algorithm. Without it, do not enable that algorithm. An
Ethereum address derived informally from a different key is no substitute.
Test identical acceptance and rejection vectors on chain and off chain.

A reader verifies the account, code hash and relevant storage proofs against an
independently validated finalized execution state root. Check chain identity,
deployment history, immutable behavior and the binding from K to the exact
storage locations. A proof for another contract or an old empty slot is
insufficient. [EIP-1186](https://eips.ethereum.org/EIPS/eip-1186) describes
proof retrieval. An RPC server saying “finalized” does not authenticate the
root. A log inclusion proof alone does not establish the slot invariant.
A fresh Ethereum consensus client also has a
[weak-subjectivity bootstrap assumption](https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/weak-subjectivity/).
Disclose the checkpoint source and age. An unavailable or disputed finality
view is unresolved.

The first successful write in finalized execution order decides. If reporting
the exact publication position, verify the transaction and its effect at that
block separately. Later state proves the retained value under the contract
invariant. It need not prove a claimed wall-clock time of publication.

## 5. Enforcing the boundary

**At P** means that the record takes effect at its canonical chain position once
settled. It does not mean comparing the `ts` of an off-chain statement with a block
timestamp. A thief can backdate a statement. An honest signature made before P
but omitted from the chosen history is also outside it. The operation permanently
selects a history, with the attendant risk of losing genuine approvals.

1. Report the chain domain, verification assumptions, evaluated block and
   settlement state. Distinguish no record through a verified position, a
   pending record, a settled record, and incomplete or stale evidence. A reader
   requiring retirement cannot pass on any of the first two or the last.
2. Once a record settles, reconstruct M and check R. For an empty choice, no
   prior K approval counts. Otherwise replay the exact retained statements,
   including key events inside that history. Cross-check G, H and A against
   the old controller rule. A signature alone cannot make H authorized.
   A handoff cut out by L is lost. Do not infer that the claimed successor
   was installed.
3. For this result, K contributes only its retained historical approvals.
   Exclude every other K statement before computing votes or doubt, including
   sibling approvals, withdrawals, rotations, rival inceptions and later
   revocations. Otherwise the historical veto returns. Preserve all evidence
   for inspection. A grant to K cannot provide an independent replacement for
   K. Require independent successor authority and exclude K as a live signer
   in the protected collection, including through an actor envelope.
4. Resolve successors under their actual controllers. Preserve live grant
   cuts, identity recovery, quorum rules, unresolved authority and real forks
   among surviving subjects. Never elect a replacement if the cutoff leaves
   no controller able to act.
5. Show the ordinary Commons result beside the chain-scoped result, the exact
   rule and differing evidence. An unrecognized profile, missing required
   evidence or a failed check cannot silently downgrade to another mechanism.
   Report a previously observed settlement that disappears on revalidation.
   Older clients retain today's answers. No implicit network use.

**A consequential trade.** A valid ordinary revocation could have been signed
before P but omitted from M. There is no reliable way to distinguish it from a
backdated revocation after P. In B the winning declaration supersedes all such
outside events, even a genuine stricter warning. Thus a compromised key that
wins publication can make previously disputed approvals count in this view.
Requiring every off-chain revocation to keep its veto would defeat retirement.
If that trade is unacceptable, do not adopt this rule. Never describe the chain
as proof that the selected history was honest.

**Availability.** Mirror the evidence manifest, historical envelopes, R, member
blobs and proofs. The chain supplies a discoverable decision, not the archive.
A reader with a valid record but missing files can establish retirement without
being able to verify the history. An eclipsed reader may see an old chain or
an incomplete transaction history. Require explicit freshness and completeness
checks for absence. Never equate a missing RPC response with an empty slot.
An offline proof speaks only about its stated chain view.

## 6. What would justify selecting this design?

| Question | Bitcoin record | Ethereum storage |
|---|---|---|
| What establishes priority? | Complete scan in validated chain order | Signature check and write-once invariant in finalized execution |
| What must a new reader obtain? | Block coverage from activation or an independently verifiable equivalent | Authenticated finalized root, contract identity, code and storage proofs |
| How does K authenticate? | Reader verifies the embedded Commons signature | Contract verifies it before the first write, reader checks the decision |
| Principal prototype risk | Completeness, relay and scanning cost | Exact Ed25519 compatibility, gas, immutable code and consensus bootstrap |

**Proposed tests before any production writer.** Use disposable fixtures and
local chains. No public-chain publication is requested.

- Replay the same handoff with a later `none`, a sibling below A, an alternate
  inception, a backdated withdrawal and different arrival orders. The protected
  history stays fixed. The ordinary result still discloses conflicts.
- Reverse the order of the owner's and thief's valid records. In each case the
  first qualifying record wins, including two in one block. Replay on a different
  chain or contract fails. A third party relaying the same signed choice changes
  nothing. An invalid or unsigned earlier record cannot occupy the slot.
- Withhold the first Bitcoin transaction while supplying a valid inclusion proof
  for the second. Reject incomplete coverage. Test orphaned blocks, rollback
  across activation, records at F−1 and F, late inception anchors, competing
  outputs, crash recovery, pruned gaps and malformed encodings.
- Supply a genuine Ethereum proof against a wrong root, stale empty state, wrong
  code, alternate deployment or wrong key slot. Require rejection. Test absence,
  a stored empty-history decision, concurrent writes and attempted overwrites.
- Withhold R or part of M, substitute signature bytes, exhaust a verification
  budget, replay a revoked grant and deliver a real successor fork. None can
  yield an unqualified success. Exercise old readers with unchanged fixtures.

**Prototype order.** Try Bitcoin first for readers already validating blocks.
One local index can serve all their collections. Compare it with a fixed
Ethereum contract for readers who need occasional, per-key proofs. Measure
the verification cost of the entire path, including bootstrap and key
authentication, before picking either.

**Review request.** Is this narrow use of consensus compatible with I10, or
does selecting the surviving authority cross a deliberate boundary? Would the
project accept a key-wide retirement across bare controller roles? Can either
chain be verified cheaply enough by a new reader without a trusted indexer?
Which failure is preferable if the key is stolen before publication?

Related work: [bare-key recovery #100](https://github.com/research-common/research-commons/issues/100),
[delegated cuts #289](https://github.com/research-common/research-commons/pull/289)
and [in-place migration #344](https://github.com/research-common/research-commons/pull/344).
This proposal leaves L-23 open. Changing the meaning of existing frozen objects
would require [major-version review](RELEASING.md). Do not select a network,
deploy a registry or change the default resolver as part of this discussion.
