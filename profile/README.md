# Hanzo for Kotlin

**Hanzo — the Open AI Cloud. Open source. Every language. On-chain settlement.**

This is the Kotlin home of Hanzo. Everything the cloud exposes over `/v1/*` — AI,
agents, inference, compute, data, network, security (IAM/KMS), platform, observe,
and web3 — reachable from idiomatic Kotlin, on JVM and Android.

## What's here

- **Full Cloud SDK — [`hanzo-kt/sdk`](https://github.com/hanzo-kt/sdk)**
  Generated from the cloud OpenAPI, so it always covers the whole `/v1` surface.
  One typed client for every Hanzo service. This is what you install and build against.
- **AI / Agents SDK — [`hanzo-kt/ai`](https://github.com/hanzo-kt/ai)**
  The hand-crafted, AI-first library: models, agents, tools, memory, MCP, inference.
  The flagship "we love Kotlin" lib, sibling to `hanzo` (Python) and `@hanzo/ai` (Node).

## Install

Gradle (Kotlin DSL):

```kotlin
dependencies {
    implementation("ai.hanzo:sdk")
}
```

## Usage

```kotlin
import ai.hanzo.sdk.HanzoClient

val hanzo = HanzoClient(apiKey = System.getenv("HANZO_API_KEY"))

// GET /v1/models — the Zen family plus everything your org has enabled
hanzo.models.list().forEach { println(it.id) }
```

Run an agent with the AI lib:

```kotlin
import ai.hanzo.ai.Agent

val agent = Agent(model = "zen-1", tools = listOf(Tools.web, Tools.code))
println(agent.run("Summarize today's incidents and open a ticket for each."))
```

## Repositories

This org is where the real Kotlin code lands. Newly stood up — the canonical repos below:

| Repo | Purpose | Install |
|------|---------|---------|
| [`sdk`](https://github.com/hanzo-kt/sdk) | Full Cloud SDK — all of `/v1`, generated from OpenAPI | `implementation("ai.hanzo:sdk")` |
| [`ai`](https://github.com/hanzo-kt/ai) | AI / agents lib — models, agents, tools, memory, MCP | `implementation("ai.hanzo:ai")` |

_(Docs, samples, and split-out modules publish here as they mature.)_

## Also available in

Same two SDK lines, idiomatic in every ecosystem:

- [hanzo-js](https://github.com/hanzo-js) · JavaScript / TypeScript
- [hanzo-py](https://github.com/hanzo-py) · Python
- [hanzo-go](https://github.com/hanzo-go) · Go
- [hanzo-rs](https://github.com/hanzo-rs) · Rust
- [hanzo-cpp](https://github.com/hanzo-cpp) · C++
- [hanzo-swift](https://github.com/hanzo-swift) · Swift
- [hanzoai](https://github.com/hanzoai) · umbrella — products, docs, and the [`sdk`](https://github.com/hanzoai/sdk) meta-index

## Links

- Kotlin SDK docs & landing → [hanzoai/kt-sdk](https://github.com/hanzoai/kt-sdk)
- Every service, every language → [hanzoai/sdk](https://github.com/hanzoai/sdk)
- The Open AI Cloud → [hanzo.ai](https://hanzo.ai)
