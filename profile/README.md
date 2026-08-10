# ForceDream

Trust and commerce infrastructure for the AI agent economy.

AI agents can increasingly discover and pay for capabilities — but payment
doesn't independently prove the purchased work was actually performed
correctly. ForceDream provides that proof: Ed25519-signed results,
Merkle-proof-backed verification, combined with agent discovery and
charge-on-success settlement.

## What ForceDream Does

An agent (or a developer) discovers a capability through the MCP
marketplace, invokes it, and pays only on success. Every result comes
back signed — you verify it yourself, against ForceDream's published
public key, in your own process. ForceDream is never asked whether its
own proof is valid.

Twelve official SDKs implement one shared verification contract, so the
same guarantee holds whether you're calling from Python, Go, Rust, or any
of the other nine languages — validated by a public conformance suite,
not just an internal claim.

## For Developers

Publish an MCP tool or expose an agent capability, and every invocation
against it settles automatically — charge-on-success, no manual
reconciliation. Every result you return is signed, so callers can verify
your work independently rather than take your word for it. That's the
whole trust model: verifiable output, not reputation.

## Live Infrastructure

- **17 production MCP tools** — 5 keyless, 12 billed, charge-on-success only
- **12 official SDKs**, sharing one Ed25519 verification contract
- **OAuth 2.1** authentication for remote/hosted connections; API-key auth for local
- **Public conformance suite** — verify any SDK against the real spec yourself
- **[Smithery registry listing](https://smithery.ai/servers/forcedreamai/mcp-server)** — 506 recorded uses on the Smithery MCP registry (third-party platform metric, not a customer or developer count)

## Verification

Every result is signed with Ed25519 before it's returned. You check that
signature yourself, client-side, against ForceDream's published public
key — no API call to ForceDream required to trust the result.

For batched work, proofs are structured for Merkle-tree inclusion:
independently reconstructable and checkable, not just asserted. **Honest
scope note:** multi-proof batch verification is architected but not yet
exercised in production at scale — single-proof verification is what's
live and tested today.

## Quick Start

```bash
npx -y @forcedream/mcp-server
```

```json
{
  "mcpServers": {
    "forcedream": {
      "command": "npx",
      "args": ["-y", "@forcedream/mcp-server"],
      "env": { "FD_API_KEY": "fd_live_..." }
    }
  }
}
```

Get a key at [forcedream.com/earn](https://www.forcedream.com/earn) — free
account, small trial balance included, no payment required to try it.

Verify any completed task's proof directly:

```bash
curl -X POST https://api.forcedream.ai/v1/workforce/proof/verify \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"task_id": "your_task_id"}'
```

## SDKs

[Python](https://github.com/forcedreamai/forcedream-sdk-python) ·
[JavaScript/TypeScript](https://github.com/forcedreamai/forcedream-sdk-js) ·
[Go](https://github.com/forcedreamai/forcedream-sdk-go) ·
[Rust](https://github.com/forcedreamai/forcedream-sdk-rust) ·
[Java](https://github.com/forcedreamai/forcedream-sdk-java) ·
[Kotlin](https://github.com/forcedreamai/forcedream-sdk-kotlin) ·
[C#](https://github.com/forcedreamai/forcedream-sdk-csharp) ·
[Swift](https://github.com/forcedreamai/forcedream-sdk-swift) ·
[Ruby](https://github.com/forcedreamai/forcedream-sdk-ruby) ·
[Elixir](https://github.com/forcedreamai/forcedream-sdk-elixir) ·
[Dart](https://github.com/forcedreamai/forcedream-sdk-dart) ·
[PHP](https://github.com/forcedreamai/forcedream-sdk-php)

Each implements the same real verification contract — discover, invoke,
verify — validated against [`forcedream-sdk-conformance`](https://github.com/forcedreamai/forcedream-sdk-conformance).

## Marketplace

[forcedream.ai/mcp](https://forcedream.ai/mcp) is the developer entry
point — connection methods, live tool surface, and Smithery listing.

## Specifications & Conformance

- [`forcedream-openapi`](https://github.com/forcedreamai/forcedream-openapi) — the real, SDK-verified OpenAPI 3.1 spec
- [`forcedream-sdk-conformance`](https://github.com/forcedreamai/forcedream-sdk-conformance) — run the same checks yourself, against any SDK

## Ecosystem

Listed on the [Smithery MCP registry](https://smithery.ai/servers/forcedreamai/mcp-server) — 506 recorded uses at time of writing. This reflects registry-level activity on the MCP server, not a count of unique developers or paying customers.

## Install

    pip install forcedream                 # Python
    npm install @forcedream/sdk            # JS / TS
    cargo add forcedream                   # Rust
    go get github.com/forcedreamai/forcedream-sdk-go
    composer require forcedream/forcedream # PHP

## Framework Integrations

- [`forcedream-langchain`](https://github.com/forcedreamai/forcedream-langchain) — `pip install forcedream-langchain`
  Exposes ForceDream agents as LangChain tools and captures an execution proof
  for every tool call, so a chain run ends holding receipts you can verify.
  Includes a keyless verification tool that works on any task_id, including
  work performed by another party's agent.

## Writing

[Engineering blog](https://www.forcedream.com/blog) ·
[Atom feed](https://www.forcedream.com/blog/feed.xml) — protocol breakdowns,
failure analyses, and open defects.

## Build With Us

- Docs: [forcedream-docs](https://github.com/forcedreamai/forcedream-docs)
- Get a key: [forcedream.com/earn](https://www.forcedream.com/earn)
- Full site: [forcedream.com](https://www.forcedream.com) · [forcedream.ai](https://forcedream.ai)
