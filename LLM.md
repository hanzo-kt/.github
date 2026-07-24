# LLM.md — hanzo-kt

Machine-oriented guide for AI agents and coding assistants working in this org.

## What this org is

`hanzo-kt` is the **Kotlin** per-language ecosystem for Hanzo — the Open AI Cloud.
Per-language orgs hold the REAL code (proof we genuinely adopt each language).

## Canonical SDK model (two lines, every language)

1. **Full Cloud SDK** — generated from the cloud OpenAPI, covers the entire `/v1`
   surface (ai, agents, inference, compute, data, network, security/IAM/KMS,
   platform, observe, web3, apps). Real code: **`hanzo-kt/sdk`**. Thin
   wrapper/docs/landing: `hanzoai/kt-sdk`. Meta-index: `hanzoai/sdk`.
2. **AI / Agents SDK** — hand-crafted flagship (models, agents, tools, memory,
   MCP, inference). Real code: **`hanzo-kt/ai`**. Flagship is Python (`hanzo`,
   `hanzoai/python-sdk`); Node is `@hanzo/ai` (`hanzo-js/ai`).

## Install

```kotlin
implementation("ai.hanzo:sdk")   // Full Cloud SDK
implementation("ai.hanzo:ai")    // AI / agents lib
```

## Brand rules (hard — never violate in any text)

- Hanzo is a full **AI SDK / AI cloud**, NOT an "LLM gateway" and NOT a proxy.
  Never position against LiteLLM.
- **Zen** models are our own family — never name upstream models.
- API paths are **`/v1/`** only — never an `/api/` prefix.
- Positioning: "Hanzo — the Open AI Cloud. Open source. Every language. On-chain settlement."

## Source of truth

`~/work/hanzo/SDK-ARCHITECTURE.md` — the canonical SDK architecture. Read it before
changing structure. A repo is identified by its immutable GitHub id, not its name.
