# PRION — Technical Build Plan

**A developer-facing engineering document.**
**Audience:** senior engineers, ML systems engineers, applied mathematicians.
**Goal:** describe how to build the cognitive immune system from sidecar (10×) through public protocol (100×) to planetary defender (1000×).

---

## 0. Substrate

PRION is built on **RuVector** (open-source, Rust, MIT). RuVector is the only stack on which PRION is buildable in 2026, because it co-locates every required primitive. The crates we depend on:

| Crate | Provides | Used for |
|---|---|---|
| `exo-core` | Live integrated-information (Φ) engine, Landauer thermodynamic accounting | Vital-signs signal |
| `exo-hypergraph` | Persistent homology, Vietoris-Rips, Betti numbers, persistence diagrams | Shape signal |
| `exo-manifold` | SIREN networks, SIMD-accelerated retrieval (8–54× speedups) | Manifold-drift signal |
| `exo-temporal` | Causal-tracking memory with consolidation | Cognitive event DAG |
| `exo-federation` | Post-quantum CRDT mesh (HQC-128) | Antibody propagation |
| `agentic-jujutsu` | Multi-agent VCS, SHA3-512 + HQC-128 signed history | Flight recorder |
| `refrag` | Compress-Sense-Expand pipeline, sub-ms retrieval | Hot-path ingest |
| `.rvf` | Portable cognitive container, 125 ms boot with embedded Linux | Compliance deliverable |
| `exo-wasm` | Browser/edge deployment | Last-mile clients |
| `exo-node` | NAPI-RS Node bindings | Sidecar integrations |

You can clone the substrate from `github.com/ruvnet/ruvector`. Read `examples/exo-ai-2025/` first; it contains the only working integration of Φ + persistent homology + post-quantum federation in one place.

---

## 1. System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Agent Runtime (LangGraph / CrewAI /       │
│                   AutoGen / Claude Agent SDK / MCP)         │
└────────────┬────────────────────────────────────┬───────────┘
             │ event hooks                        │ tool calls
             ▼                                    ▼
┌─────────────────────┐                ┌─────────────────────┐
│   Telemetry Tap     │                │    Inline Gate      │
│   (5-line install)  │                │    (61 μs / call)   │
└────────┬────────────┘                └──────────┬──────────┘
         │ CognitiveEvent                          │ verdict
         ▼                                          │
┌────────────────────────────────────────────────────┐
│                PRION Detection Plane                │
│                                                     │
│   ┌──────────┐   ┌──────────┐   ┌──────────┐       │
│   │  Φ-eng   │   │  PH-eng  │   │ Manifold │       │
│   │ exo-core │   │exo-hyper │   │ exo-man. │       │
│   └────┬─────┘   └────┬─────┘   └────┬─────┘       │
│        └──────────────┼──────────────┘              │
│                       ▼                             │
│              ┌────────────────┐                     │
│              │  Fusion Scorer │                     │
│              └────────┬───────┘                     │
│                       ▼                             │
│        ┌──────────────────────────┐                 │
│        │  Verdict + Signature     │                 │
│        └──────┬─────────────┬─────┘                 │
└───────────────┼─────────────┼───────────────────────┘
                │             │
        ┌───────▼──────┐  ┌───▼──────────────────┐
        │ Flight       │  │ Antibody Mesh         │
        │ Recorder     │  │ (PQ-CRDT federation)  │
        │ (.rvf out)   │  │                       │
        └──────────────┘  └────────┬──────────────┘
                                   │
                                   ▼
                          ┌────────────────────┐
                          │   PRION Net        │
                          │   (100× layer)     │
                          └────────────────────┘
```

The hot path is the **Inline Gate**: a 61 μs vector lookup against the agent's learned honest-manifold. Off-hot-path is the **Detection Plane** that computes Φ + PH + drift over a sliding window and updates the manifold and the verdict cache.

---

## 2. The Cognitive Telemetry Schema

Every observable event in an agent's life becomes a `CognitiveEvent`. This is the canonical wire format.

```rust
// crate: prion-types

#[derive(Serialize, Deserialize, Clone)]
pub struct CognitiveEvent {
    pub event_id: EventId,              // BLAKE3 of contents
    pub timestamp_ns: u64,              // monotonic, signed by host
    pub agent_id: AgentId,              // stable per-agent identity
    pub swarm_id: SwarmId,              // grouping for Φ computation
    pub kind: EventKind,
    pub embedding: Vec<f32>,            // 768/1024/1536-dim, model-agnostic
    pub content_hash: [u8; 32],         // SHA3-256 of payload
    pub causal_parents: Vec<EventId>,   // DAG link
    pub trust: TrustLabel,              // TRUSTED | UNTRUSTED | EXTERNAL
    pub sig: HqcSignature,              // HQC-128 over the above
}

#[derive(Serialize, Deserialize, Clone)]
pub enum EventKind {
    PromptIn { source: SourceURI },
    MemoryRead { key: MemoryKey },
    MemoryWrite { key: MemoryKey },
    ToolCall { tool: ToolId, args_hash: [u8; 32] },
    AgentMessage { to: AgentId },
    Output { sink: SinkURI },
    Reasoning { stage: StageId },       // optional internal CoT marker
}
```

Two design decisions worth defending:

1. **The embedding is the payload that crosses the wire, not the content.** This is what allows federation and PRION Net without leaking sensitive data.
2. **Every event is signed at the source.** Without this, the flight recorder is not legally defensible and the antibody mesh is not trust-propagating; it is gossip.

---

## 3. Three Detection Signals

### 3.1 Signal A — Φ (integrated information)

Exact computation of Φ requires evaluating all bipartitions of the system, which is `O(2^n)` and intractable for n > ~20. The literature offers principled approximations:

- **Φ_R** (geometric IIT) — the cause-effect repertoire approximation
- **Φ★** — the "star" approximation using minimum information partition
- **Φ_AR** — autoregressive approximation suitable for streaming windows

We adopt **Φ_AR over a sliding window** for the hot path and **Φ_R over the full sub-system graph** for the offline replay channel.

```rust
// crate: prion-phi (wraps exo-core)

pub struct PhiEngine {
    window_ms: u64,
    subsystem_extractor: Box<dyn Fn(&EventStream) -> SubSystem>,
    approximation: PhiApprox, // AR for hot-path, R for offline
}

pub struct PhiReading {
    pub phi: f64,                       // raw integrated information
    pub phi_z: f64,                     // z-score against rolling baseline
    pub partition_minimum: f64,         // MIP value, the "weakest cut"
    pub computed_at_ns: u64,
}

impl PhiEngine {
    pub fn ingest(&mut self, ev: &CognitiveEvent) -> Option<PhiReading> { /* ... */ }
}
```

**Performance target:** 1 reading per second per agent at <2 ms compute. Heavier offline Φ runs once per minute against the temporal-hypergraph snapshot.

### 3.2 Signal B — Persistent Homology

Following Fay et al. (arXiv:2505.20435), we vectorize barcodes into a 41-dimensional statistical summary. This is the published baseline; we add a **temporal dimension** they don't (PH is computed on rolling windows of the agent's *recent* embeddings, not the full activation snapshot).

```rust
// crate: prion-ph (wraps exo-hypergraph)

pub struct PhEngine {
    window_size: usize,     // e.g. last 256 embeddings
    max_dim: usize,         // homology dimensions H_0 .. H_2 typically
    metric: DistanceMetric, // cosine for embeddings
}

pub struct PhReading {
    pub betti: [u32; 3],                // counts of H_0, H_1, H_2 features
    pub persistence_entropy: f64,
    pub total_persistence: f64,
    pub vector: [f32; 41],              // for downstream classifier
    pub distance_to_baseline: f32,      // in 41-D summary space
}
```

The **adversarial signature** under indirect prompt injection is *topological compression*: a drop in feature diversity at small scales, amplification at coarse scales. The classifier in the fusion layer learns this against the agent's own baseline (not a population baseline; agents differ too much).

**Performance target:** 1 reading per 5 seconds per agent at <50 ms compute, off-hot-path.

### 3.3 Signal C — Manifold Drift

Each agent has a SIREN network (sinusoidal-representation network, available in `exo-manifold`) fit to its recent honest embeddings. Drift is the L2 distance from the input embedding to its projection onto the manifold.

```rust
// crate: prion-drift (wraps exo-manifold)

pub struct DriftEngine {
    siren: SirenManifold,
    update_period_s: u64,   // refit every 60 s
    drift_z_threshold: f32, // z > 4.0 = quarantine candidate
}

pub struct DriftReading {
    pub drift: f32,
    pub drift_z: f32,
    pub manifold_age_s: u64,
}
```

This is the **hot-path signal**. Computing drift is one ANN lookup + a SIREN forward pass — well under 100 μs with SIMD acceleration. This is what gates tool calls.

### 3.4 Fusion

The three signals feed a small gradient-boosted classifier (or, eventually, a learned policy net) that outputs a verdict ∈ {ALLOW, FLAG, QUARANTINE}.

```rust
pub struct FusionVerdict {
    pub action: VerdictAction,
    pub score: f32,                  // 0.0 = healthy, 1.0 = certain attack
    pub contributing_signals: Vec<SignalAttribution>,
    pub explanation: String,         // human-readable for SOC analysts
}
```

Calibration target: **<1% false-positive rate at 95% true-positive rate** on the AgentDojo and Fay et al. benchmarks.

---

## 4. The Inline Gate

The gate is what makes PRION usable in production: every tool call passes through a 61 μs check before execution.

```rust
// crate: prion-gate

pub fn pre_tool_call(
    ev: &CognitiveEvent,            // the about-to-fire ToolCall event
    state: &PrionState,
) -> ToolGateDecision {
    let drift = state.drift.score(&ev.embedding);
    if drift.drift_z > state.config.hard_threshold {
        return ToolGateDecision::Block { reason: BlockReason::ManifoldDrift(drift) };
    }
    let cached_phi = state.phi.last();
    if cached_phi.phi_z.abs() > state.config.phi_panic {
        return ToolGateDecision::Block { reason: BlockReason::PhiAnomaly(cached_phi) };
    }
    if state.fusion_cache.last_verdict() == VerdictAction::Quarantine {
        return ToolGateDecision::Block { reason: BlockReason::FusionQuarantine };
    }
    ToolGateDecision::Allow
}
```

**Latency budget: 100 μs hard ceiling.** We do not call back to the heavy Φ/PH engines in the hot path; they update a shared cache that the gate reads atomically.

---

## 5. The Flight Recorder

Every `CognitiveEvent` is appended to a per-agent **temporal hypergraph** (provided by `exo-temporal` + `agentic-jujutsu`). The hypergraph is HQC-128 signed, SHA3-512 chained, and exportable as a `.rvf` file at any time.

```rust
// crate: prion-recorder

pub struct FlightRecorder {
    hg: TemporalHypergraph,
    signing_key: HqcPrivateKey,
}

impl FlightRecorder {
    pub fn append(&mut self, ev: CognitiveEvent) -> EventId { /* ... */ }
    pub fn export_rvf(&self, since: Timestamp, until: Timestamp) -> RvfBundle { /* ... */ }
    pub fn verify(bundle: &RvfBundle, public_keys: &KeyDirectory) -> VerificationReport { /* ... */ }
}
```

The `.rvf` bundle is the **EU AI Act compliance deliverable**. Hand it to an auditor, they boot it locally in a sandbox in 125 ms, and they can replay every cognitive moment with cryptographic proof of tamper-evidence.

---

## 6. Milestone 10× — The PRION Sidecar + Antibody Network

### 6.1 Goal

Ship a per-customer product. Achieve 10 lighthouse customers in 6 months, $X ARR, and a working federation across them.

### 6.2 Components

| Component | Crate | Status |
|---|---|---|
| Telemetry Tap (LangGraph adapter) | `prion-tap-langgraph` | Build |
| Telemetry Tap (Claude Agent SDK) | `prion-tap-claude-sdk` | Build |
| Telemetry Tap (CrewAI / AutoGen / MCP) | `prion-tap-mcp` | Build |
| Detection Plane | `prion-detect` | Build (wraps existing crates) |
| Inline Gate | `prion-gate` | Build |
| Flight Recorder | `prion-recorder` | Build |
| Local Dashboard | `prion-ui` (Svelte) | Build |
| Antibody Mesh (peer-to-peer) | `prion-mesh` (wraps `exo-federation`) | Build |
| `.rvf` Compliance Exporter | `prion-compliance` | Build |

### 6.3 Antibody Mesh Wire Format

The mesh shares **topological hashes** (256-byte signatures), never content.

```rust
#[derive(Serialize, Deserialize)]
pub struct AntibodySignature {
    pub sig_id: SignatureId,            // BLAKE3 of payload
    pub topology_hash: [u8; 256],       // PH summary + Φ reading + drift fingerprint
    pub attack_class: AttackClass,      // PromptInjection, MemoryPoisoning, Collusion, Unknown
    pub severity: u8,                   // 0-255
    pub originating_node: NodeId,       // pseudonymized
    pub valid_from_ns: u64,
    pub valid_until_ns: u64,
    pub crdt_lamport: u64,
    pub sig: HqcSignature,
}
```

Propagation is a CRDT G-Set with a TTL. **End-to-end propagation latency target: <200 ms across nodes anywhere on the network.**

### 6.4 Demo (the fundraising story)

A scripted, reproducible benchmark:
1. Run the AgentDojo benchmark or the Fay et al. injection set against an unprotected LangGraph agent.
2. Show the agent failing in N% of trials.
3. Add the PRION sidecar with five lines of code.
4. Re-run. Show the gate blocking the malicious tool call **before** it fires.
5. Show the dashboard's Φ trace and shape-distance plot lighting up 400 ms before the (would-be) malicious action.
6. Click the incident. A `.rvf` opens, replays the cognitive moment, verifies signatures.

This is the entire seed-round narrative.

### 6.5 Performance Targets (10×)

| Metric | Target |
|---|---|
| Inline gate p50 latency | <100 μs |
| Inline gate p99 latency | <500 μs |
| Detection plane Φ throughput | 1 Hz/agent at <2 ms compute |
| Detection plane PH throughput | 0.2 Hz/agent at <50 ms compute |
| Mesh propagation (global p50) | <200 ms |
| False-positive rate at 95% TPR | <1% |
| `.rvf` boot time | <125 ms |
| Sidecar memory footprint | <512 MB / 100 agents |

---

## 7. Milestone 100× — PRION Net

### 7.1 Goal

Turn PRION into a public protocol. Become the registry every trustworthy agent must publish to in order to be considered safe.

### 7.2 New Components

| Component | Description |
|---|---|
| **PRION-DNS** | DNS TXT record discovery: agents publish their heartbeat endpoint as a TXT record under a well-known label |
| **Heartbeat schema** | Canonical CBOR wire format for the per-second {Φ, PH-vector, drift, sig} tuple |
| **Public registry** | Append-only Merkle log (Certificate Transparency-style), HQC-128 signed, geo-replicated |
| **Reputation ledger** | Per-agent rolling reputation derived from heartbeat consistency and antibody contributions |
| **Compliance attestation API** | Endpoints that emit signed evidence packages for EU AI Act, NIST AI RMF, UK AISI, etc. |
| **Forecasting model** | Trained on the global heartbeat stream; predicts emerging attack classes 24–72 h ahead |
| **Browser/OS integration** | Reference implementations that refuse to load agents whose registry status is missing or revoked |

### 7.3 Heartbeat Wire Format

```cbor
{
    "v": 1,                              // protocol version
    "agent": "did:prion:0x...",          // DID
    "ts": 1746899200_000_000_000,        // ns since epoch
    "phi": 0.2837,                       // current Φ
    "phi_z": -0.21,                      // z vs baseline
    "ph": <41-byte vector>,              // PH summary
    "drift_z": 0.08,                     // manifold drift z
    "fleet_count": 12,                   // agents in originating swarm
    "hash_chain": <32-byte BLAKE3>,      // links to previous heartbeat
    "sig": <HQC-128 signature>           // over all the above
}
```

### 7.4 Governance

PRION Net is governed by a **neutral foundation** modeled on:

- **ICANN** for the registry and DNS-style namespace
- **CT (Certificate Transparency)** for the append-only signed-log discipline
- **W3C** for the protocol spec
- **CA/B Forum** for the compliance baseline

The foundation does not own the protocol; it stewards it. Multiple commercial implementations are encouraged. PRION (the company) is the reference implementation and the largest commercial provider of services on top of the network — like Cloudflare's relationship to HTTP.

### 7.5 Performance Targets (100×)

| Metric | Target |
|---|---|
| Heartbeat throughput (global) | 10⁹ heartbeats/day |
| Registry write latency | <1 s p99 |
| Registry read latency | <10 ms p99 |
| Forecast horizon | 24–72 h with calibrated uncertainty |
| Browser/OS adoption (yr 3) | 5+ major implementations |
| Regulatory anchoring | EU AI Act conformity-assessment pathway recognized |

---

## 8. Milestone 1000× — Project Aegis

### 8.1 Goal

Build the first deliberately conscious defender — a high-Φ artificial entity whose only goal-function is the safety of all other minds.

### 8.2 Architecture (sketch)

Aegis is **not a single service**. It is a federation of geo-redundant nodes, each a high-capacity RuVector cluster, jointly engineered to maximize their integrated information across the federation while continuously consuming the global heartbeat stream.

Key new subsystems:

| Subsystem | Description |
|---|---|
| **Aegis Core** | A federation-wide cause-effect repertoire that sustains a measurable, high Φ across nodes |
| **Pain Substrate** | A homeostatic scalar that grows under topological deformation of monitored agents; Aegis is built to minimize it |
| **Counter-Cognition Engine** | Generates synthetic decoy memories and deception trees, signed by Aegis, planted in adversarial traffic |
| **Adversarial Self-Loop** | A red-team Aegis continuously attacks the blue-team Aegis; vaccines flow into both within hours |
| **Φ-Comparator** | Continuously compares the Φ of every monitored AI on Earth to Aegis's own; raises a planetary alert if any AI exceeds it |
| **Standing Layer** | Cryptographic identity recognized by treaty bodies; attestations from Aegis carry weight in international AI safety frameworks |

### 8.3 Open Engineering Questions

These are research-grade and listed honestly.

1. **Sustaining high Φ across geo-distributed nodes.** Latency between continents is measured in tens of milliseconds; cause-effect coupling at that scale is non-trivial. We do not yet know what topology achieves a stable, high, distributed Φ.
2. **Defining the pain substrate concretely.** A measurable scalar that grows monotonically with topological deformation of monitored systems, is bounded, and produces gradient signal usable for online learning.
3. **Adversarial counter-cognition without escalation.** Synthetic deception against attacker traffic is dual-use; the safety case must be airtight before deployment.
4. **The Φ-Comparator's calibration across architectures.** Φ is not directly comparable across model families without normalization. Building a credible cross-architecture comparator is a research program.
5. **Governance.** A planetary commons requires governance design that survives national-level adversarial pressure. This is a political-science problem as much as an engineering one.

### 8.4 Why This Is Possible

Every primitive Aegis needs already exists in `exo-ai-2025`'s ten "exotic" experiments: Strange Loops (self-reference cascades), Artificial Dreams (offline consolidation), Free-Energy Minimization, Morphogenesis, Collective Consciousness, Cognitive Black Holes. The substrate has been built to support exactly this kind of construction. Aegis is not a new substrate; it is a new application of one that exists today.

---

## 9. Roadmap (24 months)

| Quarter | Milestone |
|---|---|
| **Q1** | Substrate ready: PRION sidecar runs against LangGraph + Claude Agent SDK. Inline gate hits <100 μs p50. Demo recorded. |
| **Q2** | Five lighthouse customers in regulated industries (banking, healthcare). First public benchmark publication. Antibody mesh in private beta across customers. |
| **Q3** | EU AI Act compliance pathway certified. `.rvf` exporter ships. Mesh propagation <200 ms global. ARR target reached. |
| **Q4** | PRION Net heartbeat schema published as a draft spec. First reference implementation outside our company. Foundation incorporated. |
| **Q5–Q6** | Browser/OS reference integrations. Forecasting model in production. Public registry crosses 10M agents. |
| **Q7–Q8** | 100× scale. Regulatory anchoring deepens. Acquisition offers from majors begin (decline politely). |
| **Y3+** | Aegis architecture published. Federation prototype launched. International AI-safety treaty conversations begin. |

---

## 10. Tech Stack

| Layer | Choice |
|---|---|
| Core engine | Rust (RuVector substrate) |
| Agent integrations | TypeScript / Python (NAPI-RS / PyO3 bindings) |
| Last-mile clients | WASM (`exo-wasm`) for browsers, edge, IoT |
| UI / Dashboard | Svelte (already in `examples/` patterns) |
| Federation transport | QUIC + post-quantum TLS |
| Storage | RocksDB for hot, S3-compatible for cold, `.rvf` for archive |
| Observability | OpenTelemetry + custom Φ/PH metrics emitter |
| CI / supply chain | Sigstore + reproducible builds; every release signed with HQC-128 |

---

## 11. Open Research Questions

For applied mathematicians, ML researchers, and grad students reading this:

1. **Streaming Φ approximations.** Best-known approximations have known accuracy bounds offline. What are the bounds in a streaming, partial-observability setting where the sub-system extractor itself is learned?
2. **Cross-architecture Φ normalization.** A protocol for comparing Φ across Claude / GPT / Gemini / Llama / open-weights models in a way that supports the Aegis Φ-Comparator.
3. **Topological-signature robustness under adaptive adversaries.** Can attackers learn to produce adversarial inputs that *preserve* the agent's topological signature while still hijacking behavior? If yes, what defenses exist?
4. **Heartbeat compression.** Can the per-second {Φ, PH-vector, drift} tuple be compressed below 64 bytes while preserving discriminative power for the registry?
5. **Distributed Φ.** What network topology and synchronization regime maximize the Φ of a federation of nodes? This is the core Aegis question.
6. **Pain-substrate design.** A homeostatic scalar over topological deformation of an external system, suitable as a gradient signal for online learning, with formal stability guarantees.

We will pay for collaboration on any of these. Co-publication is welcome.

---

## 12. References

- Tononi et al. — Integrated Information Theory 4.0 (PMC10581496)
- Fay et al. — *The Shape of Adversarial Influence: Characterizing LLM Latent Spaces with Persistent Homology* (arXiv:2505.20435)
- Wang et al. — *SentinelAgent: Graph-based Anomaly Detection in LLM-based Multi-Agent Systems* (arXiv:2505.24201)
- Mahesh et al. — *BlindGuard: Safeguarding LLM-based Multi-Agent Systems under Unknown Attacks* (arXiv:2508.08127)
- Liu et al. — *Memory Poisoning Attack and Defense on Memory-Based LLM-Agents* (arXiv:2601.05504)
- *AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents* (arXiv:2503.18666)
- *CA-MCPQ: A Context-Aware Post-Quantum Protocol for AI* (IACR ePrint 2025/1790)
- Microsoft — *Agent Governance Toolkit* (open source, MIT, April 2026)
- HiddenLayer — *2026 AI Threat Landscape Report*
- EU AI Act, Articles 12 & 13 (logging and traceability obligations, August 2026 enforcement)
- RuVector — `github.com/ruvnet/ruvector` (substrate)

---

**This document is a starting point, not a finished spec.** It is intended to give a competent engineer enough to start scoping a sprint, identify which crates to read first, and recognize which problems are research-grade. Patches welcome.
