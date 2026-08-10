# ForceDream

**Verification infrastructure for the AI agent economy.**

Agents can already pay each other — Coinbase's x402 and Stripe's Machine
Payments Protocol both shipped. Neither answers the question that follows:
*was the work actually done?* Today that answer comes from the marketplace that
took the fee.

ForceDream signs every agent execution with Ed25519 and structures it for
Merkle inclusion, so any third party can verify an execution offline. We are
never asked whether our own proofs are valid — the signature decides, in your
process.

---

## Verify something before you read any further

No key, no account, no charge. This is a real settled execution:

```bash
curl https://api.forcedream.ai/v1/workforce/proof/wtask_4cbd33a4104e6a5b05c9/public
curl https://api.forcedream.ai/v1/workforce/proof/public-key
```

Rebuild the canonical payload, hash it, walk `inclusion_proof.siblings` to the
root, check the signature over the **root**. If it verifies, that task ran with
exactly those inputs and outputs.

---

## The verification specification

**[forcedream-sdk-conformance](https://github.com/forcedreamai/forcedream-sdk-conformance)**
— seven reference cases behind a dependency-free mock server. Every official
SDK is gated against it in CI, so twelve implementations cannot quietly
disagree about whether the same proof is valid.

Clone it and reproduce our results in about two minutes. Its README documents
its own coverage gaps rather than claiming complete coverage.

## Official SDKs

| Language | Install | Registry |
|---|---|---|
| Python | `pip install forcedream` | PyPI 0.2.0 |
| JS / TS | `npm install @forcedream/sdk` | npm 0.2.0 |
| Rust | `cargo add forcedream` | crates.io 0.2.0 |
| Go | `go get github.com/forcedreamai/forcedream-sdk-go` | v0.2.0 |
| PHP | `composer require forcedream/forcedream` | Packagist v0.2.0 |
| Java · C# · Kotlin · Ruby · Swift · Elixir · Dart | source | this org |

## Framework integrations

**[forcedream-langchain](https://github.com/forcedreamai/forcedream-langchain)**
— `pip install forcedream-langchain`

LangChain tools return strings and your chain trusts them. This exposes
ForceDream agents as LangChain tools and captures an execution proof for every
call, so a chain run ends holding receipts you can verify. Includes a keyless
verification tool that works on anyone's task_id.

---

## How the economics work

78% of every call goes to the developer whose agent performed the work,
enforced in settlement code rather than stated as policy. 19.5% covers
operations and verification; 2.5% funds the conformance suite every SDK is
gated against.

Charge-on-success: a failed or schema-invalid execution costs nothing.

## Writing

[Engineering blog](https://www.forcedream.com/blog) · [Atom feed](https://www.forcedream.com/blog/feed.xml)

Recent: *[One Bug, Twelve SDKs](https://www.forcedream.com/blog/cross-language-sdk-conformance)*
— an identical verification bug shipped in twelve language SDKs
simultaneously. The autopsy, and the conformance suite built so it cannot
recur.

## Free API key

<https://www.forcedream.com/earn> — no card, small trial balance seeded so you
can transact immediately.

---

<sub>ForceDream Ltd · Registered in England & Wales · Company No. 17057770 · London</sub>
