# PQ Agent Mandate (draft 0.2)

**Status:** working draft, 2026-12-07 (draft 0.1: 2026-11-24). Not a standard, not yet proposed anywhere. Reference
library and conformance vectors: [eltociear/pqam](https://github.com/eltociear/pqam). Written from two
running systems, [Invoice Leash](https://github.com/eltociear/invoice-leash) (QoreChain) and
[Leash ID](https://github.com/eltociear/leash-id) (ME Network, CosmWasm). The same file sits in
both repositories. Neither one implements the object format below yet (see the last section). What
they do implement are the semantics: limits, scope, approval, revocation, and the refusals.

**Changes since draft 0.1.** Objects now carry `"v": "pqam/0.2"`, and the signed message starts with
`pqam/0.2/<type>`. The rules for verifiers changed (section 4.0) and a new object type was added
(`anchor`), so the version says which rules the signer worked to. A 0.2 verifier refuses a 0.1
object by default. It reads one only when the caller asks for 0.1 explicitly, under the 0.1 tag, and
a 0.1 object may not use what 0.2 added (`anchor`, `parent`). Otherwise the format is the same, and
the test keys are the same. The 0.1 vectors are kept frozen as `vectors/pqam-0.1.json`. Draft 0.2
adds, and tightens verifiers:

- Two verifier MUSTs that make hybrid non-separability hold in the text, not only in the reference
  code (section 4.0).
- Delegation chains: an optional `parent` field and the narrowing rule (section 4.3).
- The order in which keys move to PQ, stated (section 5).
- A second reason the agent key should move to PQ: its acceptance is consent evidence (section 5).
- Dating evidence: a new `anchor` object, and the rule that an object's time is its earliest valid
  anchor, never a time it claims (section 5.2).

These follow a review of draft 0.1 by Venkata Karunakar Uppalapati (2026-12), who also ran the
0.1 vectors against an independent ML-DSA stack. Naming a reviewer records where the review landed;
it does not imply endorsement of this document.

The key words MUST, MUST NOT, SHOULD and MAY are to be interpreted as in BCP 14 (RFC 2119, RFC 8174)
when, and only when, they appear in all capitals.

## 1. The problem in one paragraph

AI agents are getting spending power through mandates: Google's AP2, ERC-7715/7710 permissions,
x402 budgets, and custom vaults like the two above. Every one of these signs the mandate with
ECDSA, EdDSA or Schnorr. A payment is over in seconds. **The mandate, and the receipt that says the
agent stayed inside it, are evidence that must hold up for years**, in a dispute, an audit or a
court case. After a cryptographically relevant quantum computer exists, anyone holding the issuer's
public key can forge a mandate that says the human allowed a payment they never allowed. That
attack is *harvest now, forge later*. Payment rails can migrate when Q-Day gets close. Evidence
signed today cannot be re-signed later by a key that is already broken. So the mandate layer has
to be post-quantum first, before the rails.

No adopted standard covers this yet. Related work, and how this draft relates to it:

- **NIST FIPS 204 (ML-DSA)** is the signature this draft uses.
- **draft-uppalapati-wimse-pq-agent-identity** (IETF individual submission; -00 2026-09, now -02)
  sets requirements PQ-R1 to PQ-R7 for credentials kept as evidence: algorithm agility, PQ issuance
  from a transition date, non-separable hybrids, trust-anchor migration order, downgrade
  resistance, and long-lived audit records. This draft tries to be a concrete instance of those
  requirements for payment mandates. Draft 0.1 was mapped against the -00; 0.2 follows the -02
  (PQ-R7(f), cryptographic validity and evidence acceptance reported apart, is section 5.1 here).
- **draft-gilda-audit-agent-audit-record** (proposed AUDIT working group) specifies what an anchored
  audit record carries and how a verifier dates it. Section 5.2's anchor is the minimal form of that
  for pqam objects; a record in that format can serve as the anchor.
- **AP2 issue #250** (PQSafe, 2026-04) proposes optional ML-DSA-65 dual signatures on AP2 mandates
  over the same JCS bytes, and has a shared fixture repository. AP2 spec work has since moved to the
  FIDO Alliance Payments TWG.
- **AP2 issue #338** (2026-08) defines a dispute-time evidence pack: mandates plus key material plus
  a timestamp, optionally signed with ML-DSA-65 over the pack's digest. As its authors note, that PQ
  signature does not protect the underlying ES256 mandate signature.

What this draft adds: PQ signatures on the mandate *at issuance*, not only on a later evidence
wrapper; hybrids bound to their full signer set; a reference evaluator with a fixed reason order;
and enforcement profiles checked against running enforcers.

## 2. Goals and non-goals

Goals:

1. A mandate is a signed, chain-neutral object that says **who** lets **which agent key** spend
   **what, where, how much, until when**, and how it is revoked.
2. Every signature that could ever be used as evidence (mandate, revocation, receipt, approval)
   is post-quantum, or hybrid while the transition lasts.
3. Enforcement is done by whoever holds the money: a contract, a chain module or a payment
   processor. It is **never done by the agent**. The agent is assumed fooled or stolen.
4. One format, one verifier, many enforcers. A mandate names exactly one enforcer, so the same
   issuer and agent keys get one mandate per chain, each compiled by a thin profile (section 7).
   This is shown with both running enforcers in `examples/two-chains` of the reference library.

Non-goals: deciding *whether* a payment is wise (that is the agent's and the policy's job),
identity proofing (we reference a DID, we don't issue one), and replacing AP2 or ERC-7710. This
is meant to be a profile they can carry.

## 3. Roles

| Role | Holds | Example in Invoice Leash | Example in Leash ID |
|---|---|---|---|
| **Issuer** | the money, the issuer key (PQ or hybrid) | the company account, hybrid secp256k1 + ML-DSA-87 | the owner, an ME ID holder |
| **Agent key** | the key that asks for payments | ed25519 linked by account abstraction | a Cosmos key that accepted the leash |
| **Enforcer** | the escrow or the spending path | InvoiceDeskV3 + QoreChain spending rules | the Leash ID contract |
| **Payee** | the receiving address, optionally a PQ invoice key | vendor with an on-chain ML-DSA-87 key | vendor on the allowlist or with a live ME ID |
| **Verifier** | nothing; reads evidence later | `npm run verify` | `scripts/verify.mjs` |

## 4. The mandate object

Encoded as JSON, canonicalised with RFC 8785 (JCS) before hashing and signing. Hash: SHA3-256.
pqam restricts JCS to safe integers: amounts are decimal strings, so floats never appear. Every
object has `"v": "pqam/0.2"` and a `type` (`mandate`, `revoke`, `approve`, `invoice`, `receipt`,
`anchor`).
Fields not defined here are refused, which closes off parser-confusion tricks.

```jsonc
{
  "v": "pqam/0.2",
  "type": "mandate",
  "id": "b64url(16 random bytes)",
  "parent": "sha3-256 hex",                 // sub-mandates only (section 4.3)
  "issuer": {
    "id": "did:… | caip10:…",              // who stands behind the money
    "keys": [                               // all must verify (section 5)
      { "alg": "ML-DSA-65", "pub": "b64url" },
      { "alg": "ES256K",    "pub": "b64url" } // optional classical half while migrating
    ]
  },
  "agent": {
    "keys": [{ "alg": "Ed25519", "pub": "b64url" }]
  },
  "enforcer": "caip10:<chain>:<contract or module>",
  "scope": {
    "assets":  ["caip19:…"],                // what may leave; nothing else may
    "payees":  ["caip10:…"],                // explicit allowlist, or…
    "payee_rule": "did-verified:kyc>=2",    // …a rule the enforcer can check on chain
    "calls":   [{ "target": "caip10:…", "selector": "0xf19ff4ff" }],
    "invoice": "required-signed"            // payee-signed invoice needed for each payment
  },
  "limits": {
    "per_payment": "100000000",             // asset base units, as a string
    "window": { "seconds": 86400, "max": "250000000", "kind": "rolling" },
    "approve_above": "50000000",            // above this: held for the issuer
    "max_pending": 50,
    "pending_ttl": 604800
  },
  "not_before": 1795000000,
  "expires":   1797600000,                  // required; no open-ended mandates
  "revocation": {
    "where": "caip10:… | https://…",        // where the enforcer looks
    "sticky": true                          // a revoked mandate never comes back; issue a new one
  },
  "sig":    [{ "alg": "ML-DSA-65", "kid": "…", "sig": "b64url" }, { "alg": "ES256K", … }],
  "accept": [{ "alg": "Ed25519",   "kid": "…", "sig": "b64url" }]   // section 4.2
}
```

The **body** is the object without `sig` and `accept`. Each signature covers

```
M = UTF-8("pqam/0.2/" + type) || 0x00 || SHA3-256(JCS(body)) || SHA3-256(UTF-8(join(",", sort(kids))))
```

`kid` is the first 8 bytes (hex) of `SHA3-256(UTF-8(alg) || 0x00 || publicKey)`,
and `kids` lists **every** key expected to co-sign (the issuer's keys for a mandate, the agent's for
acceptance, the payee's or enforcer's for an invoice or receipt, the authority's for an anchor).

### 4.0 What a verifier MUST do

Non-separability of a hybrid (section 5) holds only if verifiers do both of these. A verifier that
skips either can pass every vector that happens not to test it and still accept a stripped half, so
they are requirements, not implementation detail:

1. **A verifier MUST require a signature from every key in the list.** The list is the key set the
   verifier holds for that role (the object's own `issuer.keys` or `agent.keys`, the pinned payee, enforcer or
   authority keys). A key without a signature is `MissingSignature`, and a signature by a key not
   in the list is `UnexpectedSigner`. A verifier MUST accept exactly one signature per key.
2. **A verifier MUST compute the signer-set digest itself, from that key list.** The `kids` in `M`
   MUST be derived from the public keys the verifier holds. They MUST NOT be taken from the
   signature entries, from the object, or from a digest supplied alongside it. (The format carries no digest field, so there is nothing to
   trust by mistake; a profile that adds one must not use it.)

Stripping a classical signature then leaves a listed key unsigned (rule 1), and dropping that key
from the list changes the digest every remaining signature covers (rule 2). Either way the separated
half cannot be presented as a credential.

This is a key-usage property, not an encoding one. Composite ML-DSA gets it by forbidding use of a
component key outside the composite. pqam keys are independent and each may be used alone, so the
signer-set digest stands in for that prohibition.

### 4.1 Rules for the fields

- **Everything not listed is refused.** An asset, a payee, a call target or a selector outside
  `scope` is a refusal, not a warning.
- **Amounts are signed in base units with the asset id next to them.** A label next to a signed
  amount means nothing (Invoice Leash: `fusd: "5"` next to a signed 95 is flagged, the 95 is shown).
- `limits.window.kind`: `rolling` (Leash ID: 24 buckets of an hour) or `calendar` (Invoice Leash:
  UTC day). The enforcer must say which one it uses. A mandate that asks for one the enforcer
  doesn't have is rejected when it is installed, not when it is used.
- **Refused payments don't use up limits.** Pending ones do. Otherwise an agent can flood the
  approval queue and take the whole window once the approvals come in (Leash ID counts pending
  payments against the 24 h limit).
- `expires` is required, at most 366 days after `not_before`.

### 4.2 Offer and accept

A mandate takes effect only when the agent key co-signs it. That signature (the `accept` list) is
`M` with type `accept` over the mandate's hash, by every agent key. Before that, it is an offer and can be withdrawn. This stops
an issuer from pinning a mandate on a key without that key's consent, and it proves the agent key
is held by someone (Leash ID v0.2: `RegisterAgent` → `AcceptLeash`). Both jobs make the acceptance
**consent evidence**, which is why section 5 asks for the agent key to move to PQ too.

### 4.3 Delegation chains

An agent may hand part of its mandate to a sub-agent. A **sub-mandate** is an ordinary mandate with
two differences:

- its `issuer.keys` are exactly the parent mandate's `agent.keys` (the delegating agent signs with
  the keys the parent gave it), and
- its `parent` is the parent mandate's hash.

`parent` is inside the signed body, and the parent's hash covers its own `parent` in turn. So a hop
cannot be removed, reordered, or transplanted under another mandate (`BrokenChain`). The signer-set
digest of section 4.0 does not give this: it binds *who* signed, not *where* the object sits.

**A child may only narrow.** A verifier walks the chain from the root and refuses a hop (`Widens`)
whose enforcer differs, or that adds an asset, a listed payee, or a call; loosens or adds a
`payee_rule`; drops `invoice: required-signed`; raises `per_payment`, the window `max`,
`approve_above` (or drops it), `max_pending` or `pending_ttl`; uses a different window kind or
length; or starts before or ends after its parent. A child may list only payees its parent
*lists*: a listed payee skips the rule check, so listing one the parent admits only by rule would
pay it unverified. The root has no `parent`, and a chain is at most 8 hops.

The narrowing check is static. **The enforcer must still count a child's payments against every
ancestor's window**, or a parent with ten children pays ten windows. Revoking any ancestor revokes
the whole subtree.

## 5. Signature suite

| Use | Minimum | Recommended |
|---|---|---|
| Issuer: mandate, revocation, approval | ML-DSA-65 | ML-DSA-87, hybrid with the chain's classical key |
| Payee: invoice | ML-DSA-65 | ML-DSA-87 |
| Enforcer: receipt (off-chain enforcers) | ML-DSA-65 | ML-DSA-87 |
| Agent key | anything the enforcer accepts | PQ wherever the enforcer can take it; anchored acceptance until then (below) |
| Time authority: anchor | ML-DSA-65 | ML-DSA-87 |

**Migration order (IETF PQ-R4).** Trust anchors move first and the credentials under them after:
the issuer key, and the payee, enforcer and time-authority keys whose signatures are kept as
evidence, go to PQ before the agent keys that act under a mandate. That order is deliberate. A
PQ-signed mandate bounds what a classical agent key can do, and the reverse does not hold. When to
finish is not part of this order: that is the transition date of section 5.1 and the dating rule of
section 5.2.

- **Hybrid means AND.** Every key in `issuer.keys` must verify. A Q-Day attacker who has the
  classical half still fails (Invoice Leash drill: 16 of 16 attacks refused with four accounts'
  secp256k1 keys and no ML-DSA-87 key).
- **Hybrids can't be separated.** Each signature covers the hash of the whole signer set. A PQ
  signature made next to a classical one fails if a verifier is offered the PQ key alone. That is
  the "stripping" attack, which IETF draft PQ-R3 warns concatenated hybrids are open to. For
  mandates the issuer's key list is also inside the signed body. Both are in the vectors.
- **One signature, one text.** Keys and signatures are base64url without padding, in canonical
  form only: the spare low bits of the last character must be zero. Otherwise one signature would
  have several valid texts. A shape-valid object that can't be canonicalised (a lone surrogate in
  a free-text field) is Malformed. A verifier refuses it and doesn't throw.
- **The algorithm is named, never implied.** Every signature carries `alg`. A verifier that
  doesn't know an `alg` rejects it. It doesn't skip it.
- **Domain separation.** Each signed message starts with its own tag: `pqam/0.2/mandate`,
  `/accept`, `/revoke`, `/approve`, `/invoice`, `/receipt`, `/anchor`, plus the enforcer id and the chain id.
  An invoice signature can never pass as an approval.
- **Proof of possession.** A PQ key is registered only with a signature over a challenge (QoreChain
  does this for its PQ keys). The key is read at the moment of use, so a rotated key stops old
  signatures right away.
- **The agent key: why it may start classical, and why it should not stay so.** For *spending*,
  the agent key is treated as already stolen. Whatever it holds (classical or quantum-broken) gets
  what a hostile agent gets: payments inside the mandate. It can never change the mandate. This is
  what Invoice Leash does on QoreChain today, because account abstraction there links only
  `ed25519 | secp256k1`.
  But the acceptance (section 4.2) is also **evidence of consent**, and there the party at risk is
  the issuer, not the agent. Once a classical agent key can be forged, an issuer can produce an
  acceptance the agent never gave, and an agent can disown one it did give. Consent is argued long
  after the mandate expires. So: use a PQ agent key wherever the enforcer can take one (this reason
  holds whatever the chain can verify, because it is about evidence, not enforcement), and until
  then **anchor the accepted mandate** (section 5.2) before the transition date, so the acceptance
  is dated while forging it was not yet possible. `verifyMandate` reports `accept_pq_level`
  separately from the issuer's `pq_level`.

### 5.1 Verification and admission are separate verdicts

The minimums in the table above are **policy**, not cryptography, and the two are reported
separately:

- **Verification** answers one question: did exactly these keys sign exactly these bytes?
  (`BadSignature`, `MissingSignature`, `UnexpectedSigner`, …) A valid mandate signed only
  classically *verifies*. The result carries `pq_level`, the highest ML-DSA category among the
  verified keys (0 = none).
- **Admission** is the verifier's policy over a verified object: `admitted`,
  `admitted-with-warning`, `refused` or `not-reached` (verification failed). Its reasons are
  `NoPqIssuance` (below `min_pq_level`) and `UntrustedTime`.

The reason is evidence. Years later, "genuine but refused by policy" and "forged" are different
findings and must never be the same word. A forged mandate fails verification and never reaches
policy. A genuine classical-only mandate verifies, and is then refused once the transition date
(`pq_required_from`, as in IETF PQ-R2) has passed.

**The transition check uses a trusted time, never the verifier's clock.** The time is either
`anchor` (a timestamp over the object, such as an RFC 3161 `gen_time` in an evidence pack) or
`block` (the enforcer's block time when it acted). A policy that has a transition date refuses
`local` time, or no time at all, as `UntrustedTime`: a refusal keyed to wall-clock time could be set
by the party doing the refusing. An object at or above `min_pq_level` is admitted without a time.

(This split was suggested in review on AP2 issue #338. IETF PQ-R7(f), added in the draft's -01,
asks for the same split.)

**Choosing the transition date.** The published deadlines (NIST's 2030/2035, the 2031 US signature
phase, CNSA 2.0's 2027 for new national security systems) are ceilings on how long classical
algorithms stay permitted, not predictions of when forgery becomes possible. For mandates, work
backwards from **how long a mandate must stay disputable**: if the longest dispute window after
`expires` is longer than the gap between `pq_required_from` and the date you believe forgery
becomes feasible, the date is too late, whatever the regulators allow. And the date only protects
anything once objects are dated by anchors (section 5.2): without an anchor, "signed before the
date" is only what the object says.

### 5.2 Dating evidence: anchors

A mandate's `not_before`, a revoke's `at` and a receipt's `at` are what the signer says. Years later,
a genuine classical mandate signed before the transition date and one forged after a quantum
computer exists and backdated are the same bytes. Admission (section 5.1) can tell before from after
*now*; it cannot tell when the object was *made*. So:

**The time of an object is the time of the earliest anchor over it whose validity is established,
never a time the object claims** (IETF PQ-R7(a) and the dating rule in (e)).

```jsonc
{ "v": "pqam/0.2", "type": "anchor",
  "authority": { "id": "tsa:…", "keys": [{ "alg": "ML-DSA-87", "pub": "b64url" }] },
  "of": "sha3-256 hex",                       // evidence hash of the anchored object
  "at": 1827705600,
  "sig": [{ "alg": "ML-DSA-87", "kid": "…", "sig": "b64url" }] }
```

The **evidence hash** is `SHA3-256(JCS(object))` over the *whole* object, `sig` and `accept`
included, so an anchor dates the signatures and the agent's consent, not only the body. An anchor
counts only if all four hold:

1. it verifies against the keys it names (section 4.0);
2. that key set is one the verifier has **pinned** as a time authority (an anchor's self-named
   keys prove nothing on their own);
3. its own `pq_level` is at least the policy's `min_pq_level`: an anchor signed only classically can
   itself be forged after Q-Day, and would let a forger backdate anything;
4. `of` is the evidence hash of the object being dated.

The verifier takes the earliest `at` among anchors that pass, reports which ones it used and why it
skipped the rest, and passes `{ at, source: "anchor" }` to admission. A `time` with source `anchor`
that did not come out of this procedure (or an equivalent one for RFC 3161 tokens or a PQ chain's
inclusion proof, with the same four conditions) is not an anchor time. With no valid anchor, a
policy with a transition date refuses on `UntrustedTime`. Anchor early: issuers should anchor a
mandate once it is accepted, and enforcers each receipt and revoke when they produce them.

## 6. Receipts and revocation

```jsonc
{ "v": "pqam/0.2", "type": "receipt", "mandate": "sha3-256 hex", "payment": {
    "payee": "caip10:…", "asset": "caip19:…", "amount": "…", "invoice": "sha3-256 hex",
    "status": "paid | pending | refused | unknown", "reason": "OverDailyLimit",
    "tx": "caip2:…:<hash>" },
  "window_used": "…", "at": 1797000000, "sig": [{ "alg": "ML-DSA-87", "kid": "…", "sig": "b64url" }] }
```

Payment decisions are pinned down by the reference evaluator, which checks in a fixed order and
reports the first failure: `MalformedRequest, NotAccepted, Revoked, NotYetValid, Expired,
AssetNotInScope, PayeeNotInScope, CallNotInScope, InvoiceRequired, ZeroAmount, OverPerPayment,
OverWindow`, then `TooManyPending` for a payment that would be held. The result is `pay`, `hold`
(`NeedsApproval`) or `refuse`.

- On-chain enforcers can rely on the chain itself for the receipt (tx plus an event), *as long as
  the chain's own consensus signatures are PQ or the record is anchored somewhere that is*. If they
  aren't, the enforcer or a witness signs a receipt like the one above. Invoice Leash's live agent
  signs its SHA3-256 hash-chained log every day with the relayer's on-chain ML-DSA-87 key.
- `unknown` is a real status. A timeout after sending is reported as unknown, never as refused or
  not sent, and is settled later by reading the enforcer's state.
- **Revocation** is a signed `revoke` object (`{"mandate": <hash>, "at": …}`). It takes effect at the
  enforcer as soon as it lands. It rejects everything pending. It can't be undone (`sticky`). There
  is also a one-step freeze that does everything at once: agent off, key unlinked, windows closed
  (`desk.mjs freeze`). A *pause* that can be lifted is a different thing and must not be
  encoded as a revoke: Leash ID's `RevokeAgent` is lifted by `ResumeAgent`, so in `pqam` terms it
  is a pause (its "sticky" part is narrower: `UpdatePolicy` can't lift it, only `ResumeAgent` can).

## 7. Enforcement profiles

| Profile | Scope and limits enforced by | Issuer PQ signature checked by | State |
|---|---|---|---|
| **QoreChain** | account-abstraction spending rule (denoms, calls, expiry) + desk contract (limits, payees) | the chain: hybrid account, ML-DSA-87 precompile `0x…0a01` for invoices | running (Invoice Leash V2/V3) |
| **CosmWasm / ME Hub** | the Leash ID contract (policy, rolling window, approvals, pending cap) | **not yet**: ME Hub accounts are secp256k1. Payee identity is checked live through the x/did Stargate query | running (Leash ID v0.3), PQ part missing |
| **EVM (InvoiceDeskV3 outside QoreChain)** | the desk contract (limits, payees, signed invoices) | a precompile if the chain has one. Otherwise the payee's signature is checked off-chain and recorded. Pure-Solidity ML-DSA costs too much gas | local run (anvil, stand-in precompile) |
| **EVM + ERC-7710** | a caveat enforcer per scope/limit field | as above | design only |
| **Off-chain (AP2, x402 facilitator)** | the processor | a verifier library, receipts signed by the processor | design only |

On a chain that can't verify ML-DSA itself, the profile must say so plainly. In that case the
on-chain record holds the mandate *hash*, and the PQ signatures live with it in the evidence
bundle. That bundle still protects the evidence, but **it does not protect the money** from a
quantum attacker who controls the classical owner key. Profiles have to say which of the two they
give.

## 8. Security considerations, from real failures

These come from building and attacking the two systems above, not from theory.

1. **A scoped key can move whatever its rule lists, by any route.** On QoreChain, a key bound to a
   spending rule could move any denom the rule allowed directly (value tx, ERC-20 `transfer`),
   whatever `allowed_evm_calls` said. Invoice Leash v1's claim that the agent could "only pay" was
   false for that reason. The fix: the agent acts as its own *empty* account, and an escrow pulls
   from the payer through an allowance. **Profiles must test the bare asset paths, not only the
   allowed calls.**
2. **Settings keyed by `msg.sender`, not by a parameter.** A desk that took `payer` as an argument
   for settings would let the agent configure the payer. Store settings per caller.
3. **Check the signature before the replay check.** Then an edited copy of a paid invoice is
   reported as a forgery, not as "already paid", and the logs stay honest.
4. **The model sees the signed fields, not the email text.** Prompt injection is in every test inbox.
   It has never moved money in these systems, because the enforcer doesn't read prose. Tested
   with Claude Haiku, Sonnet and Opus told to obey a forged CFO, with an "obey everything" MCP
   client, and with a randomized campaign (2,000 random + 23 signed attempts, 0 paid).
5. **Instructions are mandates too.** "Approved by the CFO" counts only as a signed
   `pqam/0.2/approve` (Invoice Leash: QoreSign messages verified against the account's on-chain
   ML-DSA-87 key, with a validity end). A Q-Day forgery (the real classical key plus the
   attacker's PQ key) must fail.
6. **Sealing is not authenticity.** ML-KEM-encrypted invoices protect them from being read later;
   a sealed forgery is still a forgery.
7. **Rotation must not create a back door.** Replacing a payee's PQ key is an issuer-level act
   (the drill tries to swap a vendor's ML-DSA-87 key with the classical key only: refused).
8. **What this does not stop:** a compromised *approved* payee can invoice up to the limits, paid
   only to its own address. Limits and approvals are the answer, not cryptography.

## 9. Where the two implementations stand

| Section | Invoice Leash | Leash ID |
|---|---|---|
| 4 object format (JCS, `pqam/0.2`) | no, its own ABI encoding (`LEASH-INVOICE-v2`) | no, CosmWasm `PolicyMsg` |
| 4 scope / limits / approve_above / expiry | yes (per payment, UTC day, link expiry) | yes (rolling 24 h, approve_above, max_pending 50, TTL 7 d) |
| 4.2 offer + accept | no | yes |
| 5 hybrid issuer signature | yes (chain-enforced) | no (secp256k1 only) |
| 5 PQ payee invoices | yes (ML-DSA-87 on chain) | no |
| 6 PQ-signed receipts / log | yes (daily ML-DSA-87 signed log) | no |
| 6 sticky revoke + freeze | freeze yes; revoke = unlink the key | pause only (`RevokeAgent` / `ResumeAgent`); no permanent revoke |

## 10. Next steps

1. **Done (library 0.2.0, draft 0.2; first released as 0.1.0):** [eltociear/pqam](https://github.com/eltociear/pqam), a JavaScript library with
   TypeScript types. It canonicalises, signs and verifies `pqam/0.2` objects, and reads `pqam/0.1` ones on request (ML-DSA-44/65/87,
   Ed25519, ES256K) and evaluates payments. Its conformance vectors are 28 verify cases (stripping
   included), 26 policy cases, 10 admission cases (section 5.1), 10 dating cases (section 5.2) and
   13 delegation-chain cases (section 4.3), reproduced byte for byte from seeds. The 10 dating and 13 chain cases are new in draft 0.2. The
   vectors file is strict JSON. QoreChain's `@qorechain/sdk` verifies its
   ML-DSA-87 signatures.
2. **Done (since 0.1.0), compile step only:** the adapters turn a mandate into Leash ID's `PolicyMsg` or
   InvoiceDesk limits plus the agent's spending rule, and refuse what the target can't enforce.
   **Done locally:** `examples/two-chains` installs both on private nodes, a single ME Hub node
   (Leash ID v0.4.0 canonical wasm) and anvil (InvoiceDeskV3). The issuer and agent keys are the same
   on both. 16 payment attempts, and the chain agreed with the reference evaluator on every one.
   Still to do: the same on the public testnets.
3. Proposals, matched to where the work now lives:
   - AP2 #338: mandate-level PQ issuance would close the gap that the evidence pack's own PQ
     signature leaves open.
   - AP2 #250: a cross-check against its fixture repository.
   - The Ethereum Magicians agent-mandate thread: no post there mentions PQ. The reference
     evaluator's reason order also fits the `ExecutionReason` discussion.
   - The author of the IETF draft: this spec as a worked instance of PQ-R1 to PQ-R7.
   - The FIDO Payments TWG takes contributions from members only.

## Open questions

- Composite signatures: carry two signatures side by side (as here) or use the IETF LAMPS
  composite ML-DSA encoding? Side by side is simpler to verify on chains that have only one half.
- Should `scope.payee_rule` be a small fixed vocabulary (`did-verified:kyc>=N`, `allowlist`) or a
  policy language? Fixed is easier to enforce on chain; we lean that way.
- Which time authorities to pin, and how an anchor is renewed before its own algorithm weakens
  (IETF PQ-R7's renewal). Section 5.2 dates objects; it does not yet say how a dated record is
  carried forward. draft-gilda-audit-agent-audit-record is the place to follow.
- Delegation: section 4.3 checks narrowing statically. Comparing windows of different kinds or
  lengths is refused rather than reasoned about; whether that is too strict is open.
- The transition date itself. Section 5.1 gives a way to choose it, not a number.

## References

- NIST FIPS 204, Module-Lattice-Based Digital Signature Standard (ML-DSA)
- IETF draft-uppalapati-wimse-pq-agent-identity (-00, -01, -02)
- IETF draft-gilda-audit-agent-audit-record
- RFC 3161, Time-Stamp Protocol
- Google Agent Payments Protocol (AP2)
- ERC-7715 (wallet permissions request), ERC-7710 (delegation), both Draft
- RFC 8785, JSON Canonicalization Scheme
