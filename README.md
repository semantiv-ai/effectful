# effectful

**LLM task pipelines → Effect.ts programs.**

Current coding agents ask an LLM for a list of tasks, then execute them one by one — making subsequent LLM calls for workflow dependencies as they go. The pipeline lives in the agent's head, not in your code.

**effectful** takes a different approach: given a task, the LLM returns a structured workflow — a DAG of typed operations with explicit dependencies. That workflow gets **compiled into an Effect.ts program** that has the exact orchestration baked in.

The result is a **lazy, composable, auditable computation** — a program you can inspect, modify, cache, retry, and run — not just an output you have to trust.

## Why

```
Traditional Agent:
  prompt → LLM → tool call → result → LLM → tool call → result → ... → final answer
  (imperative, sequential, opaque, fragile)

effectful:
  prompt → LLM → pipeline DAG → compile → Effect program → execute
  (declarative, parallel where possible, typed, replayable)
```

- **Typed**: Every node declares what it produces, what can fail, and what it needs — `Effect<Output, Error, Context>`
- **Lazy**: The program is a value. Nothing runs until you say so. Inspect it, transform it, cache subtrees.
- **Parallel**: Independent nodes execute concurrently. Dependencies are respected automatically.
- **Recoverable**: Failed nodes don't crash the run. Retry, replace, or reroute — the pipeline knows the dependency graph.
- **Cached**: Intermediate results persist. Change one input, only the affected subgraph reruns.
- **Observable**: Built-in tracing, spans, and provenance. Every result is traceable to its source.
- **Composable**: Pipelines are values. Compose them, nest them, chain them.

## How It Works

### 1. The LLM returns a pipeline, not tool calls

```typescript
const pipeline = await planPipeline(
  "Analyze Tesla's financials and identify risks"
)
// Returns a typed DAG:
// {
//   nodes: [
//     { id: "sec", task: "fetch10K", deps: [] },
//     { id: "revenue", task: "extractRevenue", deps: ["sec"] },
//     { id: "risks", task: "identifyRisks", deps: ["sec"] },
//     { id: "compare", task: "crossValidate", deps: ["revenue", "risks"] },
//     { id: "report", task: "synthesize", deps: ["compare"] }
//   ]
// }
```

### 2. The compiler produces an Effect program

```typescript
const program = compile(pipeline)
// Returns: Effect<Report, PipelineError, AgentContext>
// This is a VALUE — nothing has executed yet
```

### 3. You control the execution

```typescript
// Inspect the plan
console.log(program.nodes) // see the full DAG

// Run it
const result = await Effect.runPromise(program)

// Or run with custom context
const result = await program.pipe(
  Effect.provide(TestContext),  // swap in test data
  Effect.retry(Schedule.exponential("1 second")), // retry policy
  Effect.withSpan("due-diligence"), // observability
  Effect.runPromise
)
```

### 4. When things change, only rerun what's affected

```typescript
// New data contradicts the revenue figure
const updated = await rerun(program, {
  invalidate: ["revenue"],  // only this and its dependents rerun
  cache: previousResults     // everything else stays cached
})
```

## Quick Start

```bash
npm install @semantiv/effectful
```

```typescript
import { planPipeline, compile } from "@semantiv/effectful"
import { Effect } from "effect"

// 1. Plan
const pipeline = await planPipeline("Research competitors of Stripe")

// 2. Compile
const program = compile(pipeline)

// 3. Run
const result = await Effect.runPromise(program)
```

## Packages

| Package | Description | Status |
|---------|-------------|--------|
| `@semantiv/schema` | Pipeline DAG types and validation | 🚧 |
| `@semantiv/compiler` | DAG → Effect.ts compiler | 🚧 |
| `@semantiv/runtime` | Execution engine with caching, retry, observability | 🚧 |
| `@semantiv/planner` | LLM prompt templates for pipeline generation | 🚧 |

## The Idea

Every agent framework today runs an imperative loop: call the LLM, execute what it says, call it again with the result. The "plan" exists only as context in the conversation — it's not a data structure you can inspect, optimize, or replay.

What if the LLM's job wasn't to *do* things, but to *describe what to do*? What if it returned a program instead of an output?

That program — a typed, lazy Effect computation — gives you everything the imperative loop doesn't: parallelism, caching, error recovery, observability, auditability, composability, and incremental recomputation.

This is what **effectful** builds.

## Status

🚧 **Early development** — the architecture is designed, implementation is underway.

Built by [Semantiv AI](https://semantiv.ai).

## License

MIT
