# Nicholas Davis

I build production AI systems solo, and I measure whether they actually work.

The second half is the part I care about. Most AI work ships a demo and reports the happy path. I
build the harness that tries to prove the thing wrong first.

Before AI I ran an outdoor services business, so I bias toward tools simple enough for an operator
and strong enough for production.

## Things you can check in five seconds

A live MCP server, listed in the official [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=agentflow):

```bash
curl -X POST https://agentflow.watch/mcp \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

A spec-compliant x402 paywall on Base mainnet — returns a real payment challenge:

```bash
curl -i "https://agentflow.watch/v1/risk?address=0x8F0387b46a0C6601511be054ec37A0b6AE61fCF1"
```

The index behind it: **477,413 wallets tracked · 302,894 transfers indexed · 434 labelled agents**.

## What I'm actually good at

**Measurement that survives contact with reality.** Results from my own work, including the ones
that went against me:

- A live experiment running four frontier models against a **random-choice control arm**, with
  per-model cost accounting. The control is beating most of the models. I publish that.
- A pre-registered ablation with a train/holdout split and a 123-minute embargo gap. It confirmed
  one hypothesis and returned a **null** on the other. I published the null.
- Measured a case where **one bar of feature/outcome overlap inflated apparent accuracy by 11
  percentage points** — the difference between a signal and an artifact.
- Built a ledger reconciler that **refuses to report a number** unless the reconstruction closes
  exactly to the observed balance. It killed three of my own earlier answers, which looked right
  and disagreed with each other by thousands of dollars.
- Added a fail-closed evidence gate to the one code path that could reach a wallet: it now blocks
  any rule the repo's own audit marks unproven. The request that would previously have gone
  through no longer does.

**Shipping.** Cloudflare Workers, D1, Hono, TypeScript, Python. Real suites behind the things that
matter — 575 tests in one repo, 616 and 123 in two others.

## Selected work

| | |
|---|---|
| [agentflow](https://github.com/Viraltbh/agentflow) | Wash/sybil screening + Real-Agent Index for Base. MCP server, x402 paywall, live on mainnet. |
| [attention-scanner](https://github.com/Viraltbh/attention-scanner) | Headless market-data collector, verified 2-minute cadence, append-only evidence. Read-only by design. |
| [prediction-edge-kit](https://github.com/Viraltbh/prediction-edge-kit) | Validate a claimed edge before risking money. 26 tests reproduce known historical failure modes. |
| [toolmint](https://github.com/Viraltbh/toolmint) | Drop-in auth, metering and billing for MCP servers. |
| [x402-starter](https://github.com/Viraltbh/x402-starter) | Drop-in x402 paywall for Cloudflare Workers. |

## Available for contract work

Short engagements welcome. I'd rather be judged on a scoped paid trial with a clear pass/fail than
on a résumé — give me something narrow and check the output.

[LinkedIn](https://www.linkedin.com/in/nicholasdavis2015) · [X](https://x.com/Viraltbh)
