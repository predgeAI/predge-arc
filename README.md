# predge-arc — a Bitcoin-final verdict layer for agent settlement, live on Circle Arc

Two things run in this repo, both live on Arc testnet:

1. **Agent settlement stack** — a native ERC-8004 validator with the guarantee the field is
   missing: the acceptance test is committed *before* the work exists, the verdict is
   ed25519-signed and un-rewritable, and the validator stakes native value (USDC on Arc,
   rBTC on Rootstock via the [companion repo](https://github.com/predgeAI/predge-rootstock))
   that anyone can slash on-chain if it lies. Plus a minimal ERC-8183 job where the
   independent evaluator seat is filled by Predge, so settlement runs off a committed test
   instead of "the client is also the evaluator."
2. **Cachet — prediction-market resolution** (the first vertical) — a commit-before-outcome
   oracle plus a real market that settles native USDC solely from the oracle. Bound by
   `commitMarket` before the outcome is knowable, `postResolution` reverts on any rewrite,
   free views for any Arc consumer.

Both halves settle in native value with no admin override, no upgrade path, no way to delete
history. The mechanism is one primitive, applied twice.

## Bonded refund arbiter (Arc mainnet, 2026-09-18)

Circle's [Refund Protocol](https://github.com/circlefin/refund-protocol) hands one address the
arbiter seat, and its own README carries a security notice that an arbiter can drain other users'
payments through early withdrawal. The x402r refund extension makes that seat pluggable, so the
open question is not whether refunds can be automated but who is allowed to rule.

`PredgeRefundArbiter` takes the seat and constrains it:

- **Commit first.** A ruling records `sha256(evidence)` and the direction before any money moves.
- **Stake.** Every ruling is backed by native value held in the contract.
- **Slashable, with nothing for a challenger to forge.** `challenge` takes no evidence from the
  caller. It compares the hash the arbiter cited against the hash the party filed on-chain under
  its own key, so a ruling that cites evidence nobody filed loses the bond and an honest ruling
  reverts every challenge. Honest rulings are reclaimable after the window.

The earlier version of this contract accepted evidence bytes from the challenger and hashed
whatever it was handed, which meant any caller with any bytes could take the bond. A searcher did
exactly that to the validator bond on Arbitrum One within seconds of it being staked. Both
contracts were rewritten on 2026-09-18 to compare two commitments written in advance by two
different parties. What the bond covers is narrow and worth stating plainly: it catches an
arbiter that fabricates the record it claims to have read. It does not establish that a ruling
was correct, and a review of it has findings still open.

Live on Arc mainnet with a one-day challenge window (redeployed 2026-10-03: `rule()` now requires the evidence it cites to have been filed on-chain first, which closes a same-block path to an honest operator's bond):

| Contract | Address |
|---|---|
| PredgeRefundArbiter | [`0xA9c39e9aEd452Ee638a10aC10f6A6288C4Ca6E89`](https://explorer.arc.io/address/0xA9c39e9aEd452Ee638a10aC10f6A6288C4Ca6E89) |
| MockRefundProtocol (demo target) | [`0xf6659f725B3F790287a75f7A83C373E2a3D908aa`](https://explorer.arc.io/address/0xf6659f725B3F790287a75f7A83C373E2a3D908aa) |

A full run on mainnet, both directions. The payer files evidence, the arbiter rules citing exactly
that record, the refund lands, and the challenge then reverts, because an honest ruling cannot be
slashed: [fileEvidence](https://explorer.arc.io/tx/0xd17d7a737beaaffad69373ff963a4dac12b37e6f3fe3cf9bd0b1347d28736234) ·
[rule](https://explorer.arc.io/tx/0x9eb2727dfce551fdc41dbe4238be9caf154e0947deed19b94cba68c2790da448).
Then a ruling citing evidence nobody filed, which loses the bond to whoever calls first:
[challenge](https://explorer.arc.io/tx/0x2e328b348c44415e8c0e95d87a8d9e4c7b45ab392976e080a9db18a3f27801f6).
Receipts in `deployments/arc-mainnet/arbiter-demo.json`. That run used the previous arbiter (`0xA1533757…5Ad967`, mock `0x0e9c70D2…38b8F0`), which is still on chain and no longer used.

A note on size, because it decides whether any of this works. That challenge cost 0.00103 USDC in
gas against a 0.001 USDC bond, so catching a liar lost money. `minBond` on the live contract is now
0.05 USDC. A bond that does not cover the challenger's gas buys no scrutiny, however slashable it
is on paper.

The previous, exploitable arbiter (`0x0A63f412…0212CD`) and validator bond
(`0x7ba297Af…1Bcf4D29`) are still on chain. Nothing stakes to them.

```bash
node script/deploy-arbiter.mjs     # ARBITER_TARGET=<refund protocol> to skip the mock
node script/demo-arbiter.mjs       # rule, verify the refund landed, slash it
```

## Live on Arc mainnet (chainId 5042, deployed 2026-09-17)

Deployed with `script/deploy-mainnet.mjs`; every deploy tx confirmed (`0x1`), every address returns
bytecode, and the bond's `disputeWindow()` is `86400`. Explorer: https://explorer.arc.io. Mainnet
addresses differ from the testnet ones; don't mix them. `PredgeValidatorBond` was redeployed on 2026-10-03 (v2.1) so its dispute window runs from the verdict, not the stake; the previous bond `0x9AF82336…290FDA` is still on chain and nothing new stakes to it.

| Contract | Arc mainnet address |
|---|---|
| PredgeSettlement | `0x3474Bd2747cb1D430C2F56050433fa5D6b1C82A5` |
| PredgeOracle | `0x53685Feb21939DDA09CeB94e549f42faF51B01DA` |
| PredgeAgentValidator (ERC-8004) | `0xbe601d486D821450F9248ab91891736B1a09699F` |
| PredgeValidatorBond (v2.1, 2026-10-03) | `0xfeE8b89eb8aa2499F7025Cd9aaEB13a4b046d0d1` |
| AgentJob (ERC-8183) | `0x8B9589B8F5857dDe080Ac68e8B370c3bA5E74495` |
| PredgeSignalVault | `0x8Af9C2aBb1f4A480200d257F122E95930d017984` |

`script/live-loop-mainnet.mjs` ran one full loop with a live signed Predge signal (ed25519 verified
offline) through validator, bond, ERC-8183 job and settlement: 8/8 transactions confirmed, e.g.
[validationResponse](https://explorer.arc.io/tx/0xb544e5af433cba2cf367ab2528726e9706664f66e396fb1b922ed2a722c4c59a)
and [payForRoute](https://explorer.arc.io/tx/0x1628b4926207083bb4b5c3cd0b19b5f438087eeb1a9c8123cf1f0f3c06895dff).
Receipts: `deployments/arc-mainnet/live-loop-*.json`.

**Old signing key.** The signals in `deployments/arc-mainnet/live-loop-*.json` (September 2026) were signed by Predge key `13fa3d18a369e6c7`. That key was revoked on 21 October 2026 (reason in the [key registry](https://api.predge.io/.well-known/predge-keys.json): Railway environment variable breach). The records are kept unchanged as history. A current verifier rejects them, so do not rely on their signatures.

## Agent settlement stack — live on Arc testnet (chainId 5042002)

| Contract | Address | What |
|---|---|---|
| `PredgeAgentValidator` | [`0xA15337574F97…675Ad967`](https://testnet.arcscan.app/address/0xA15337574F97856Ce253671E946aD5c9675Ad967) | Native **ERC-8004 Validation Registry** with commit-before-outcome |
| `PredgeValidatorBond` v2.1 (2026-10-15) | [`0x032B045a…2E1246b5`](https://testnet.arcscan.app/address/0x032B045aB8f652829125882f4022328B2e1246b5) | Slashable USDC bond, **same code as Arc mainnet v2.1**: dispute window of 1 day, counted from the verdict. Source verified on the explorer. Record: `deployments/arc-testnet/PredgeValidatorBond.json` |
| `PredgeValidatorBond` v1 (retired) | [`0xCDd95Bd9…55d2acF`](https://testnet.arcscan.app/address/0xCDd95Bd9a0f0C5dc7a4E0bf196Af6374055d2acF) | Old August demo bond: 1 s window counted from the stake. Do not use |
| `AgentJob` | [`0x77DdcEe7…0Ed19Aaa`](https://testnet.arcscan.app/address/0x77DdcEe79Ca671f7Af36ff73A055900A0Ed19Aaa) | Minimal **ERC-8183 job** where Predge fills the evaluator seat |

Three commands, each one an on-chain live run:

```bash
npm run settlement:demo    # request → deliver → response, refusals, offline check
npm run bond:demo          # honest verdict unslashable → a lie is slashed 0.001→0 USDC
npm run job:demo           # ERC-8183 job settled by Predge as the named evaluator
```

## Cachet — prediction-market resolution — live on Arc testnet (chainId 5042002)

| What | Link |
|---|---|
| `PredgeSettlement` contract | [`0x3474Bd2747cb1D430C2F56050433fa5D6b1C82A5`](https://testnet.arcscan.app/address/0x3474Bd2747cb1D430C2F56050433fa5D6b1C82A5) |
| Agent purchase — `/v1/whales/latest`, $0.005, redeemed by tx hash | [`0x153ee694…3b8c96`](https://testnet.arcscan.app/tx/0x153ee694c352baff424ddf770021196edac2f25a3649dedefad042c4263b8c96) |
| Agent purchase — `/v1/wallets/leaderboard`, $0.01, gateway found the event itself | [`0x6296c95b…a082f5`](https://testnet.arcscan.app/tx/0x6296c95b4bdb7c363d79ba0374f7e2c7ebc0f63adc81524c23b2a7ac3fa082f5) |
| Hash-chain anchor (live key registry) | [`0x99e60bfa…7745e6`](https://testnet.arcscan.app/tx/0x99e60bfa7ebd187e5893854f747552126250d9b8b75d4ba84c523a9c817745e6) |
| **`PredgeOracle`** — outcome resolution | [`0xF160AbE664C34CF4C117101b4308bb16325a1ABc`](https://testnet.arcscan.app/address/0xF160AbE664C34CF4C117101b4308bb16325a1ABc) |
| Pre-commit — signed call recorded while the market was still open | [`0x6c602e9f…d52d83db`](https://testnet.arcscan.app/tx/0x6c602e9fb2e5f4ad272779bb44f620b5966dff111decde7053230cffd52d83db) |
| Resolution — outcome welded to that commitment | [`0xfc5494b1…95363fe5da`](https://testnet.arcscan.app/tx/0xfc5494b132552936ba49c6bccc289ee9199ad8233460116cf427cc95363fe5da) |

## Companion repos

- **[predgeAI/predge-rootstock](https://github.com/predgeAI/predge-rootstock)** — the same
  agent-settlement primitives on Rootstock testnet, plus a `VerdictAnchor` that batches
  every verdict daily and posts the merkle root as `OP_RETURN` on Bitcoin L1. On Rootstock
  the native token is rBTC, so the bond is literally Bitcoin at risk. Ships a "portable EVM"
  tutorial documenting exactly what changes when you move this Solidity across.
- **[predgeAI/rsk-l402-adapter](https://github.com/predgeAI/rsk-l402-adapter)** — Express
  middleware that lets any Rootstock-hosted API accept Lightning L402 payments and record
  them on-chain via `PredgeAgentValidator`, so the same slashable-bond machinery adjudicates
  disputes even for payments that lived on Lightning. Payment on Lightning, dispute on Bitcoin.

## The resolution layer — **Cachet** (`PredgeOracle`)

> *Pli cacheté* — the sealed envelope. From the 1600s, scientists claimed a discovery
> they could not yet publish by lodging it in a form nobody could read but everybody
> could later verify: Galileo announced Saturn's rings as an anagram, Hooke did the
> same for his law of elasticity, and the Académie des Sciences kept sealed envelopes
> whose seal and date proved afterwards who knew first — while making it impossible to
> quietly revise the claim. A commitment scheme, three centuries before the term existed.

Arc gives prediction markets USDC gas, onchain FX, compliance and deterministic
finality. What it has no deployed answer for is *what actually happened* — Circle's own
reference implementation resolves through a mock whose admin pushes the result. Cachet is
that missing layer, and its guarantee is structural rather than a promise:

1. **Commit first.** `commitMarket` records `keccak256` of the ed25519-signed call
   **while the market is still open**; the chain timestamps it.
2. **Then resolve.** `postResolution` **reverts** unless that market was committed
   first — so an outcome can never be chosen with hindsight.
3. **Never rewrite.** A resolution is written exactly once. There is no edit path,
   no upgrade, no admin override — not even the publisher can change it.

That is the property token-vote oracles lack, where a vote can rewrite "truth"
after the money is known. Any Arc contract settles against it through free views
(`getResolution` / `isResolved` / `outcomeOf` / `commitLeadTime`) — monetisation
stays on the x402 data API, because an oracle you must pay to read is not an oracle.

Watch the chain enforce both refusals live:

```
npm run oracle:demo
# [1/5] resolving an uncommitted market   -> reverted: NotCommitted
# [5/5] rewriting a settled resolution    -> reverted: AlreadyResolved
```

## Verify a resolution without trusting us

**In a browser:** [predge-verify.vercel.app](https://predge-verify.vercel.app) — one page, no build,
no library, no Predge server for steps 1-3. Save it to disk and it keeps working.

**On the command line:**

```
node verify-cachet.mjs <marketId>          # or: --platform polymarket --ref <marketRef>
```

`verify-cachet.mjs` is a single standalone file. It imports **no Predge code**, holds no
secret, and needs nothing but a public Arc RPC endpoint. Read it before you trust it —
that is the point. It checks, in order:

1. **the chain's own record** — resolved outcome, and that the commitment timestamp
   precedes the resolution. Nobody can revise this; the contract has no edit path.
2. **the bytes behind the hash** — `keccak256(canonical)` must equal the contentHash the
   chain recorded, proving the bytes you are reading are the bytes that settled.
3. **the ed25519 signature** over exactly those bytes.
4. **the signing key** is listed *active* in Predge's published registry.
5. `--deep`: **the registry itself is anchored on Arc**, so even the key list is attested
   by the chain rather than by a web server that could be swapped tomorrow.

A fully verified resolution — every step, live, nothing skipped:

```
node verify-cachet.mjs 0x7bd8746e2832545a34ca4685d7a8972c7c862961a78366f812a166de8fc3ad0b --deep

[1] PASS  resolved as YES; committed 4s before the outcome was recorded
[2] PASS  keccak256(canonical) == the chain's contentHash · via on-chain (embedded)
[3] PASS  ed25519 signature valid · key a122cc09…d997e4
[4] PASS  key listed and active · kid a122cc095c0f7fe5
[5] PASS  registry hash anchored on-chain · sha256 3229c5f0…feb96f
VERIFIED
```

Follow what that does **not** rest on. The signed bytes came from the chain, not from us.
The key is published — and the published list is itself hash-anchored on Arc, so swapping
it out later would not go unnoticed. The only thing left to trust is arithmetic.

Any failure prints `FAIL` and exits non-zero. A verifier that cannot fail is decoration —
so here are two real failures it produces today:

- A resolution whose `attestationRef` is a **URL** fails at step 2 when that URL is gone:
  a hash whose preimage lives on someone's web server proves only that *something* was
  committed. Publish with `oracle.mjs resolve … --embed` and the entire signed envelope is
  written **on-chain**, so verification survives predge.io disappearing entirely.
- A resolution signed with an **ephemeral demo key** passes steps 1–3 and then fails at
  step 4, because a signature under an unpublished key proves only that *someone* signed.
  Set `ORACLE_SIGNING_KEY` to the key listed in the registry for a resolution that verifies
  end to end.

## The whole story in one command

```
npm run e2e
```

Runs the complete loop on Arc testnet and prints an explorer link for every step: the chain refuses
a hindsight resolution, Predge pre-commits its signed call, a real market deploys **bound to that
commitment**, two wallets stake native USDC on opposite sides, the outcome settles, the chain
refuses to rewrite it, the market settles **itself** from the oracle (no admin, no arguments), and
the winner claims real USDC while the loser is owed nothing.

A recorded run — [`ExampleMarket 0x0A63f412…0212CD`](https://testnet.arcscan.app/address/0x0A63f412B9Af24a92B04ad596F32D4568A0212CD):

| Step | Tx |
|---|---|
| Pre-commit (signed call, before the outcome) | [`0x844a01bb…d68dce45`](https://testnet.arcscan.app/tx/0x844a01bbe3ce10f8923f5af1f5a244aff956a9ed6857cba80b501a72d68dce45) |
| Stake 0.02 USDC on YES | [`0xee590559…8213e0fc`](https://testnet.arcscan.app/tx/0xee590559c237115f71410a5df0453297bd7a59203d9a8a422e4dc5fb8213e0fc) |
| Stake 0.01 USDC on NO | [`0xf228b0e2…b02ea8554`](https://testnet.arcscan.app/tx/0xf228b0e2d3313d3fdb5bee8d5553440b7621c3363701fdec8364dd8b02ea8554) |
| Resolution — 17s after the commitment, welded to it | [`0x9f1ffcdc…5e6561f7`](https://testnet.arcscan.app/tx/0x9f1ffcdce02fb8befc3b6e1106fc7bb902421e621bab386788c03ac45e6561f7) |
| Market settles itself from the oracle → PAYOUT_YES | [`0xaebeb45f…22f46be3`](https://testnet.arcscan.app/tx/0xaebeb45f2fff344c3d8ac8d4582354dd034eb210883fba075f335e0322f46be3) |
| Winner claims 0.03 USDC (own stake + the losing pool) | [`0x89dfe559…4f2dbe813b`](https://testnet.arcscan.app/tx/0x89dfe5590e81c8b3b808f219f5a5f63233e361b7c541fafdc0773e4f2dbe813b) |

Four refusals in that run came from deployed code, not from a README: `NotCommitted`,
`AlreadyResolved`, `BettingClosed` (no risk-free bet once the outcome is known) and
`NothingToClaim`.

Reproduce the anchored digest yourself:

```
curl -s https://x402-api-production-266e.up.railway.app/.well-known/predge-keys.json | shasum -a 256
# 3229c5f0c0edecb083adf99c8683d8131da1b0d263a3f898ea4a24d386feb96f
# anchored on Arc: 0xe8f6e9a3…8d1129e7
```

That digest changed once, on purpose, and the change is the feature. The registry
originally published one key and hashed to `914c69c9…` (anchored by
[`0x99e60bfa…7745e6`](https://testnet.arcscan.app/tx/0x99e60bfa7ebd187e5893854f747552126250d9b8b75d4ba84c523a9c817745e6));
adding the `cachet-oracle` key produced `3229c5f0…`, which was re-anchored by
[`0xe8f6e9a3…8d1129e7`](https://testnet.arcscan.app/tx/0xe8f6e9a363b983f40936bc5da86973c4161559396df1463aeefe98cb8d1129e7).
Both anchors stand, so the key list has a dated, on-chain history rather than a
current state someone could quietly rewrite. Any edit to the registry moves its
hash — which is exactly why it is worth anchoring, and why an anchor is
worthless unless you re-run it after every change.

## How it works

```
 agent.mjs (own Arc wallet)          arc-gateway (NO private key)         Circle Arc testnet
 ──────────────────────────          ────────────────────────────         ──────────────────
 1. GET /v1/whales/latest  ────────► 402 + quote
                                     {contract, route_hash, amount_wei,
                                      request_id, redeem_token}
 2. payForRoute(route_hash,          ─────────────────────────────────►   PredgeSettlement
    request_id) {value: amount}                                           emits Paid(payer,
                                                                          route, amount, ts,
                                                                          meta=request_id)
 3. GET …  X-Arc-Redeem: <token> ──► checks the token, then verifies ◄──  reads receipt/logs
    + X-Arc-Payment: <tx>            the Paid receipt
    (or ?request_id=… and let  ────► …or scans Paid events for
     the gateway watch)              the request_id memo
 4.                        ◄──────── 200 + data + receipt info
```

- **USDC is Arc's native token** — `msg.value` *is* the payment. No ERC-20
  approvals, no gas token juggling: the money and the gas are the same asset
  the agent already holds.
- **The gateway holds no key.** It only reads Arc. Funds accumulate in the
  contract; the owner withdraws via the contract's own `withdraw()`.
- **One payment, one unlock.** `request_id` is single-use; replays get `409`.
- **The token, not the memo, unlocks the data.** `request_id` travels on-chain as the
  payment memo, so it is public the moment you pay — anyone watching `Paid` events could
  otherwise race your retry and read what you bought. `redeem_token` comes back only in the
  402 body, never touches the chain, and is required on redemption. Keep it secret.

## Signal-Vault — an agent manages an on-chain USDC posture (DeFi track)

Same repo, second leg. `PredgeSignalVault` (contracts/PredgeSignalVault.sol) is a
minimal native-USDC vault on Arc whose **posture** — `SHORT / FLAT / LONG` a
synthetic exposure — is steered only by Predge's **ed25519-signed** smart-money
whale consensus. It depends on no external DeFi protocol (Arc testnet is thin):
deposits are plain `msg.value`, depositors can always withdraw, the owner can
pause, and posture changes only through
`rebalance(bytes32 signalHash, int8 direction, string attestationRef)` — callable
only by the keeper. Every rebalance emits the signal hash + attestation reference,
so the vault's whole decision history is auditable on-chain.

```
 vault-keeper.mjs (agent + keeper)            PredgeSignalVault (Arc)
 ────────────────────────────────            ──────────────────────
 1. sense   signed whale consensus  ──┐
    (live x402  OR  self-signed sample) │
 2. verify  ed25519 off-chain:         │   trust boundary: the keeper verifies
    JCS-canonical + DER-prefix key,    │   the signature OFF-chain and commits
    PIN to /.well-known/predge-keys    │   signalHash = keccak256(canonical) +
 3. decide  net_flow / smart_wallets / │   attestationRef ON-chain, so anyone
    direction  ->  SHORT|FLAT|LONG     │   can re-verify the keeper's inputs for
 4. act    rebalance(hash,dir,ref) ────┴──►  free via Predge's registry + /verify
```

**Trust boundary (disclosed):** verifying ed25519 in Solidity is expensive, so
the keeper verifies the Predge attestation off-chain (`node:crypto`, DER prefix
`302a300506032b6570032100` + raw 32-byte key, signature over the JCS-canonical
bytes, then key-pinned to the live registry) and records the signal hash +
reference on-chain. The vault **trusts the keeper**; the keeper's inputs are
**independently verifiable** by anyone via Predge's free registry and `/verify`.
It never rebalances on a signal that fails verification.

Live on Arc testnet ([full lifecycle + tx table in HACKATHON.md](HACKATHON.md#defi-track--signal-vault)):
vault [`0x8B9589B8…E74495`](https://testnet.arcscan.app/address/0x8B9589B8F5857dDe080Ac68e8B370c3bA5E74495),
deposit, then two verify-gated rebalances (**FLAT→LONG**, **LONG→SHORT**) and a
correct no-op **HOLD**.

## Run it

Requires Node 20+.

```bash
npm install

# one-time wallet setup (testnet only; keys live in gitignored .env)
npm run genwallet        # operator wallet — fund at faucet.circle.com (Arc Testnet, USDC)
npm run setup-agent      # agent's own wallet, auto-topped-up from the operator

# terminal 1 — the seller
npm run gateway          # http://localhost:8402  (GET / lists the catalog)

# terminal 2 — the buyer
npm run agent                                        # $0.005 whale trades, redeem by tx hash
node agent.mjs --route /v1/wallets/leaderboard --watch  # gateway finds the payment event itself

# anchor the audit trail on Arc
node anchor.mjs --keys                # anchor sha256 of the live predge-keys.json
node anchor.mjs --hash <64-hex>       # anchor a signed-calls chain-head content hash
node anchor.mjs --verify <64-hex>     # prove a hash is anchored (scans Paid events)

# --- Signal-Vault (DeFi track) ---
npm run test:vault                    # unit-test the verifier + decision rule
npm run deploy-vault                  # deploy PredgeSignalVault to Arc (writes vault/deployment.json)
node vault-keeper.mjs deposit 0.01    # deposit native USDC into the vault
node vault-keeper.mjs run --sample riskon   # signed signal -> verify -> decide -> rebalance (LONG)
node vault-keeper.mjs run --sample riskoff  # a flip -> rebalance (SHORT)
node vault-keeper.mjs state           # read the vault's on-chain posture + last signal
npm run vault:smoke                   # zero-spend connectivity check of every surface
# real signed feed instead of the sample (needs a funded Base buyer wallet):
#   npm install @x402/fetch @x402/evm viem
#   BUYER_PRIVATE_KEY=0x… node vault-keeper.mjs run --live
```

The contract is already deployed; `npm run deploy` only exists to reproduce it
from source (`contracts/PredgeSettlement.sol`, solc 0.8.26, optimizer 200 runs).

## Endpoints (gateway)

The gateway runs publicly on Arc **mainnet** (chain 5042) at
**<https://pay.predge.io>**. `GET /health` returns the live chain id and head
block; any paid route returns a real 402 quote to anyone, with no key or account
required.

| Route | Price | Notes |
|---|---|---|
| `GET /v1/whales/latest` | $0.005 | Latest Polymarket whale trades |
| `GET /v1/wallets/leaderboard` | $0.01 | Top wallets ranked by edge, not raw win rate |
| `GET /v1/status/:requestId` | free | Quote payment status (gateway scans Arc) |
| `GET /v1/receipts/:txHash` | free | Decode any `Paid` receipt |
| `GET /` , `GET /health` | free | Catalog / liveness |

Prices mirror the production x402 price card. **Data honesty:** production sells
live data on Base + Solana; every production data route is paid, so this demo
serves frozen samples in the exact production response shapes, labeled
`data_source: "sample"`. The quotes, payments, receipts and verification are
all real and on-chain. No production credentials are embedded anywhere.

## Files

```
contracts/PredgeSettlement.sol   settlement + receipt contract (deployed pre-hackathon)
script/deploy.js                 compile + deploy + first settlement tx
script/genwallet.js              operator wallet generator
script/setup-agent.mjs           agent wallet generator + top-up
lib/arc.mjs, lib/env.mjs         shared chain plumbing / env loader
gateway/server.mjs               arc-gateway (402 quote → on-chain verify → unlock)
gateway/catalog.mjs              what's for sale + sample payloads
agent.mjs                        autonomous buyer demo
anchor.mjs                       hash-chain anchoring + verification CLI

contracts/PredgeSignalVault.sol  DeFi-track vault: signal-driven USDC posture on Arc
script/deploy-vault.mjs          compile + deploy PredgeSignalVault (solc 0.8.26)
vault-keeper.mjs                  the agent: sense -> verify(ed25519) -> decide -> rebalance
vault/signal.mjs                 signed consensus (live x402 or self-signed sample)
vault/attest.mjs                 offline ed25519 verify + JCS canonical + registry key-pin
vault/decide.mjs                 transparent posture rule (SHORT/FLAT/LONG)
vault/vault.mjs                  Arc plumbing (ABI, deposit, rebalance, read state)
vault/samples.mjs                frozen sample consensus payloads (prod shape)
vault/config.mjs, vault/test.mjs config + unit tests (verifier + decision rule)
```

## Env

Copy `.env.example` → `.env`. Testnet keys only, never committed. `ARC_RPC`
defaults to `https://rpc.testnet.arc.io`; the public RPC rate-limits, so every
chain call retries transient `-32011` errors with backoff.

## Support the work

Predge is independent and self-funded. If it's useful, you can back development directly — any chain works:

| Chain | Address |
|---|---|
| **EVM** (ETH / Arc / Rootstock / Robinhood / Base) | `0x9084f5000E07C7133D6dA5eE4f271AB6D1821144` |
| **Bitcoin** | `bc1q50nqg5lxkac9mwqdnj6lt0369mg8snkfam0e3p` |
| **Solana** | `9dxMRRtC7RKZH5rFZpUywjmnQ87H9qHhtW43u5LYmpV` |
| **TRON** (TRX / USDT-TRC20) | `TVeWNcGwisQaL5Ge5B3GHG4tN5xX5VGxuU` |

More at [data.predge.io/settlement](https://data.predge.io/settlement).
