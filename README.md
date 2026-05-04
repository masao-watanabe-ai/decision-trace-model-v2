# decision-trace-model

AI produces signals.  
Only the runtime produces decisions.

Decision Trace Model is not a framework.  
It is a decision protocol.

This repository is the canonical specification for Decision OS v2.
It defines the data structures, flow semantics, and component responsibilities
that all participants in the decision protocol must follow.

---

## Decision Flow

```
Interaction → Signal → Decision (Runtime) → Boundary → Human → Ledger
```

| Layer | Role |
|---|---|
| **Interaction** | The triggering input: a user action, system event, or external stimulus |
| **Signal** | AI, GNN, or agents emit scored predictions and assessments — not decisions |
| **Decision (Runtime)** | The runtime evaluates signals and produces the sole authoritative decision |
| **Boundary** | Policy and compliance guards that may block, escalate, or route to human review |
| **Human** | Human confirmation or override when required by the boundary |
| **Ledger** | Append-only record of the complete decision trace |

---

## Decision Authority

This is the central invariant of the Decision OS protocol.

| Component | Role | Produces decisions? |
|---|---|---|
| AI model | Emits signals | **No** |
| `decision-trace-gnn-core-v2` | Learns from ledger, emits signals | **No** |
| Agent / orchestrator | Coordinates interactions | **No** |
| Behavior tree | Optional runtime evaluation mechanism | **No** |
| Decision contract | Optional runtime evaluation mechanism | **No** |
| Human | Confirms or overrides when escalated by runtime | Only on override |
| `decision-runtime-core` | Evaluates signals, checks boundaries, finalizes decisions | **Yes — sole authority** |

The runtime is the only component that may populate `decision.issued_by`.  
That field is schema-enforced as an enum: `decision-runtime-core | human_reviewer`.  
AI, GNN, and agents are structurally excluded.

The runtime is the only component that may populate `boundary.evaluated_by`.  
That field is schema-enforced as a constant: `decision-runtime-core`.

A decision without `input_signals` is invalid.  
A decision without `runtime_metadata` is invalid.  
These constraints are enforced in the schema.

AI does not decide.  
GNN does not decide.  
Agents do not decide.  
Contracts do not decide.  
Behavior trees do not decide.  
Only the runtime produces decisions.

---

## Core Principles

In Decision OS v2, the separation of concerns is strict:

- **`interaction-core-v2`** produces structured interactions — the entry point to the flow
- **AI models / GNN / agents** emit signals — scored predictions, risk assessments, anomaly scores
- **`decision-runtime-core`** evaluates signals, checks boundaries, and produces the authoritative decision
- **`decision-trace-ledger-core-k2`** records every decision trace as an immutable, append-only history
- **`dtm-view-core-v2`** makes traces understandable and auditable by humans
- **`decision-trace-gnn-core-v2`** learns from ledgered traces and emits new signals — it does not decide

---

## Role in Decision OS

This repository defines the **conceptual model** for Decision OS v2.

It specifies the structures and semantics that all components implement.

| Component | Role | Produces decisions? |
|---|---|---|
| `decision-trace-model` | Conceptual specification — this repository | — |
| `interaction-core-v2` | Produces structured interactions, routes them to the runtime | No |
| `decision-runtime-core` | Sole execution authority — evaluates signals and produces decisions | **Yes** |
| `decision-trace-ledger-core-k2` | Append-only memory — records every decision trace | No |
| `dtm-view-core-v2` | Visualization — makes decision traces understandable | No |
| `decision-trace-gnn-core-v2` | Learning — learns from ledgered traces, emits signals | No |

The model does not execute.  
It defines what execution must produce.

---

## Architecture

```
AI / GNN / Agent
      ↓  (emits signals)
   Signal
      ↓
decision-runtime-core  ←  evaluates signals, applies decision logic
      ↓  (finalizes decision)
   Boundary  ←  policy guards, compliance checks, human gates
      ↓  (if escalated)
   Human  ←  confirms, overrides, or defers
      ↓
decision-trace-ledger-core-k2  ←  append-only, immutable record
      ↓
dtm-view-core-v2  ←  visualize and audit traces
      ↑
decision-trace-gnn-core-v2  ←  learns from ledger, emits new signals
```

---

## Schemas

```
schemas/
├─ signal.schema.json            — standalone signal (v2 primary, for AI/GNN emitters)
├─ decision-trace.schema.json    — complete decision trace record (v2 primary)
├─ decision-ledger.schema.json   — append-only ledger record (v2 primary)
├─ ontology.schema.json          — semantic structure of decision elements
├─ decision-contract.schema.json — rule definitions (legacy optional)
└─ behavior-tree.schema.json     — execution flow definitions (legacy optional)
```

**`signal.schema.json`** — Used by AI models and GNN to validate signals before
submitting them to the runtime. Enforces `emitted_by` as an enum that excludes
the runtime. Signals must never contain decision fields.

**`decision-trace.schema.json`** — The primary trace record. Enforces that
`decision.issued_by` is restricted to the runtime, `decision.input_signals`
requires at least one entry, `boundary.evaluated_by` is always the runtime,
and `interaction` is required as the flow entry point.

**`decision-ledger.schema.json`** — The append-only ledger record written by
`decision-trace-ledger-core-k2`. Enforces immutability, integrity metadata,
and runtime provenance.

**`decision-contract.schema.json`** and **`behavior-tree.schema.json`** are
retained as legacy optional schemas. They may be used as internal evaluation
mechanisms inside the runtime. They are not protocol-level interfaces.

---

## Examples

Three example domains illustrate how v2 decision traces are structured.
Each example demonstrates the full flow:

```
Interaction → Signal (AI/GNN) → Runtime Decision → Boundary → Human (if required) → Ledger
```

### Manufacturing

Material selection decision trace for engineering design.

- AI model emits corrosion risk score and cost signals
- Runtime evaluates signals, selects material
- Safety and regulation boundaries checked → ALL_PASSED
- Ledger records trace

### Retail

Store promotion decision trace for operational store decisions.

- AI model emits inventory risk and demand signals
- Runtime evaluates signals, selects promotion action
- Budget and policy boundaries checked → ALL_PASSED
- Ledger records trace

### GNN Anomaly

Decision trace triggered by the GNN learning layer.

- `decision-trace-gnn-core-v2` emits anomaly score 0.91 and pattern drift signal
- Runtime evaluates GNN signals — anomaly exceeds threshold
- Boundary triggers HUMAN_GATE → decision escalated
- Human review required before processing resumes
- Ledger records ESCALATE decision

**This example makes the GNN role explicit:** the GNN emits signals.
The runtime reads them and decides. The GNN never decides.

Each example includes:

| File | Purpose |
|---|---|
| `trace-example.json` | v2 decision trace: Interaction → Signal → Decision → Boundary → Ledger |
| `ledger-example.json` | Append-only ledger record with integrity metadata |
| `ontology.json` | Semantic structure of v2 decision elements (retail, manufacturing) |
| `decision-contract.dsl` | Legacy optional: rule definitions used by runtime |
| `behavior-tree.yaml` | Legacy optional: execution flow used by runtime |

---

## Legacy Compatibility

The following concepts from v1 remain supported as **optional implementation
mechanisms** within the runtime. They are not the decision authority.

| Legacy Concept | v2 Status | v2 Owner |
|---|---|---|
| Decision Contract | Optional runtime mechanism | `decision-runtime-core` |
| Behavior Tree | Optional runtime mechanism | `decision-runtime-core` |
| Human Boundary | Retained as Boundary concept | `decision-runtime-core` |
| Decision Engine | Superseded by runtime | `decision-runtime-core` |

The runtime may use contracts and behavior trees internally to structure
its evaluation logic. But they do not make decisions — the runtime does.

---

## Related Repositories

### Core

- [decision-runtime-core](https://github.com/masao-watanabe-ai/decision-runtime-core)
- [decision-trace-model](https://github.com/masao-watanabe-ai/decision-trace-model)
- [decision-trace-ledger-core-k2](https://github.com/masao-watanabe-ai/decision-trace-ledger-core-k2)

### Input / Interaction

- [interaction-core-v2](https://github.com/masao-watanabe-ai/interaction-core-v2)

### View

- [dtm-view-core-v2](https://github.com/masao-watanabe-ai/dtm-view-core-v2)

### Execution

- [multi-agent-orchestrator-core-v2](https://github.com/masao-watanabe-ai/multi-agent-orchestrator-core-v2)

### Learning

- [decision-trace-gnn-core-v2](https://github.com/masao-watanabe-ai/decision-trace-gnn-core-v2)

### Design

- [decision-trace-studio-v2](https://github.com/masao-watanabe-ai/decision-trace-studio-v2)

### Legacy

- [interaction-core](https://github.com/masao-watanabe-ai/interaction-core)
- [dtm-view-core](https://github.com/masao-watanabe-ai/dtm-view-core)
- [Decision-Trace-Ledger-Core](https://github.com/masao-watanabe-ai/Decision-Trace-Ledger-Core)
- [decision-trace-gnn-core](https://github.com/masao-watanabe-ai/decision-trace-gnn-core)
- [multi-agent-orchestrator-core](https://github.com/masao-watanabe-ai/multi-agent-orchestrator-core)
- [decision-trace-studio](https://github.com/masao-watanabe-ai/decision-trace-studio)

---

## Articles

Blog
[https://deus-ex-machina-ism.com](https://deus-ex-machina-ism.com)

LinkedIn
[https://www.linkedin.com/in/masao-watanabe/](https://www.linkedin.com/in/masao-watanabe/)

---

## License

MIT License © 2026 Masao Watanabe
