# IntentNet Explorer: A Conversational Knowledge Graph System for Interactive Plan Sensemaking
## Purpose of This Document
This document captures the full design conversation behind IntentNet Explorer — a system for turning plans, specs, and architectural conversations into interactive, spatially navigable knowledge graphs. It is intended as a brainstorming seed for an agent collaborator. Every major design decision, open question, and architectural choice is documented here. The goal is not to be prescriptive about implementation but to establish the conceptual foundations so an agent can reason about, extend, and challenge this design.

***
## Part 1: The Core Problem
### 1.1 Plans Are Inert Documents
Most plan-viewing experiences treat plans as static prose artifacts. You read them linearly, you cannot see the structure, you cannot follow threads across sections, you cannot ask questions anchored to specific claims, and you cannot see how a decision in section 4 relates to a constraint in section 9. The plan is dead on arrival.

The reframe: **a plan is a model of intent, not a document.** It is a multi-layered graph of concepts, decisions, principles, work items, risks, and code — all of which relate to each other in typed, directional ways. The document is just one serialization of that model.
### 1.2 The Target Experience
The target experience is inspired by Cities Skylines and real-time strategy games: the ability to zoom all the way out and see the whole system as a high-level topology, then drill all the way in to a single node and understand what it means, what depends on it, what decision produced it, and what code implements it. This is a native desktop experience targeting consoles, handhelds, and PCs — an RTS-inspired visualization, not a web application. Sensemaking is fundamentally spatial — people need to navigate a space, not scroll a document.

The viewer should enable three activities that no existing tool combines:
1. **Browsing** — navigate the graph spatially, follow edges, zoom between levels of detail
2. **Internalizing** — click a node and get a rich page of content: prose, linked concepts, questions, decisions
3. **Question capture** — pin questions to specific nodes; questions become first-class graph objects that can be resolved, escalated, or become architectural decisions
### 1.3 The Sensemaking Layer for an Agentic Factory
The StrongDM Software Factory describes an agentic loop for building software: **Seed → Validation Harness → Feedback Loop. Tokens are the fuel.** The seed is the starting intent (a spec, a screenshot, an existing codebase). The harness validates outputs against real customers, real integrations, real economics. The feedback loop reintroduces sample outputs as inputs until the system converges.

IntentNet Explorer is the **sensemaking surface** for that loop. Each component of the Factory maps to a layer of the system:

- **The Factory's Seed is the plan graph.** The Factory assumes you have a seed; IntentNet Explorer makes that seed navigable, interrogable, and structurally explicit. A spec dropped into the system is not consumed and forgotten — it becomes a live graph that agents and humans can query, challenge, and extend.
- **The Factory's Validation Harness is the traceability layer.** Does every code symbol trace back to an intention in the graph? The harness checks outputs against intent. IntentNet Explorer's traceability graph does the same — unconnected symbols surface as gaps, drift detection catches intent violations, and the whole review loop is a continuous harness run.
- **The Factory's Feedback Loop is the conversation-as-extraction pipeline.** Reader questions become graph nodes. Answered questions become new edges. Updated edges trigger document regeneration. Outputs become inputs. The graph grows through conversation — the same self-correcting cycle the Factory describes, applied to sensemaking rather than code generation.
- **"Tokens are the fuel" maps to the open type registry.** The Factory says to convert obstacles into representations models can understand — traces, screen captures, transcripts, incident replays. Each of those is a `com.plan.*` type appended as a turn in cxdb. The graph ingests anything the Factory produces.

The vision: an agent running the Factory loop looks at IntentNet Explorer to understand the current state of the seed, decide what to build next, and verify that what was built matches what was intended. A human does the same — at a different zoom level, on the same graph.

The Factory's loop is an abstraction. Three concrete products implement it, and each maps directly to IntentNet Explorer's architecture:

| Factory Product | IntentNet Explorer Layer | Role |
|---|---|---|
| **cxdb** | Storage (§6.1) | The graph substrate — turns, entities, blobs. The unified store beneath all five semantic layers. |
| **Attractor** | Execution visibility (§6.2) | The DAG-of-phases engine that agents traverse. IntentNet Explorer visualizes where in the DAG the agent is, what phase completed, what edge was taken. |
| **StrongDM ID** | Provenance / authorship (§6.3) | Every node needs a "who." ID provides identity for humans, workloads, and agents — the authenticated author behind every `[EXTRACTED]` edge. |

These are one implementation of patterns that could come from other systems — any append-only store, any DAG executor, any identity provider could fill the same roles. The Factory demonstrates a coherent stack where all three are designed together. For readers interested in the Factory's approach, see [factory.strongdm.ai](https://factory.strongdm.ai).

### 1.4 Plan-Code Drift as a System Integrity Problem
Untraced code is like an untyped value in a strongly typed system — it is a structural defect, not a style issue. A code symbol that exists outside the plan graph is not merely undocumented; it is *unaccounted for*. It may implement an intention that was never articulated, contradict a principle that was never checked, or duplicate a concept that already exists under a different name.

The system axiom: **false positives are cheap; undetected drift is expensive.** A traceability check that flags a symbol the author already intended is a two-second dismiss. A symbol that silently drifts from the plan's intent graph is a compounding integrity failure — every downstream decision that assumes the plan is accurate is now wrong. The cost asymmetry is extreme, so the system defaults to flagging aggressively and lets the author dismiss cheaply.

### 1.5 Code Review as Graph Review
As a project progresses, code review should include a construction and commit of a **code mapping** — a connection between code symbols and the plan's concept graph. Unconnected parts of the symbol graph need explaining. Connected parts inform the review. Reviews should be about **functionality and intent**, not just diff lines. The gap between what the plan specifies and what the symbol graph covers *is* the review surface.

***
## Part 2: The Graph Model
### 2.1 A Plan Has Five Semantic Layers
A plan is not a flat list of items. It has at least five distinct semantic layers, each with its own graph topology and visualization idiom:

| Layer | Content | Best Visualization | Key Question |
|---|---|---|---|
| **Axioms / Principles** | Constraints, first-order beliefs, non-negotiables | Flat list with tag/weight clustering | "What is this design optimizing for?" |
| **Concepts / Ontology** | Domain entities and semantic relationships | Labeled directed concept map | "What is this thing and how does it relate?" |
| **Work Items** | Epics, tasks, sub-tasks with dependencies | DAG, WBS tree | "What gets built and in what order?" |
| **Decisions / ADRs** | Choices made, options considered, consequences | Timeline + provenance graph | "Why does it work this way?" |
| **Risks / Assumptions** | Unknowns, bets, potential failure modes | Heat map or causal loop | "What could go wrong?" |
| **Traceability** | Code-to-plan links, coverage gaps, drift signals | Coverage overlay, orphan highlight | "Is every code symbol accounted for in the plan graph?" |

Below all five sits the **Code Symbol layer** — the AST-derived graph of the actual codebase. The code layer is special: the code IS the document for that layer. No generation needed.
### 2.2 The Formal Vocabulary
Plans contain several types of knowledge that are rarely named explicitly:

| Term | Definition | Where It Appears |
|---|---|---|
| **Constraint** | A rule the design cannot violate | arc42 §2, SpecKit constitution |
| **Principle / Axiom** | A first-order belief guiding tradeoff decisions | HVE Working Agreement, SpecKit constitution |
| **Architectural Decision (ADR)** | A specific choice made with context and consequences | Architecture Decision Records |
| **Quality Attribute** | A non-functional requirement (perf, security, reliability) | arc42 §10, ISO 25010 |
| **Dependency** | Directional relationship where one thing requires another | Graph edges |
| **Risk** | A decision or uncertainty with negative potential | arc42 §11 |
| **Assumption** | An unstated belief the plan relies on being true | Rarely captured — a known gap |
### 2.3 The Unified Graph Data Model
The underlying store is a **temporal property graph** — append-only, nodes and edges only grow (invalidation replaces deletion):

```
EntityNode {
  id: node_id
  type: "concept" | "axiom" | "work_item" | "decision" | "risk" | "symbol" | "turn"
  label: string
  properties: {}
  valid_from: timestamp
  valid_to: timestamp | null  // null = currently valid
}

EdgeTypes:
  TurnNode → [EXTRACTED] → EntityNode   // provenance
  TurnNode → [PARENT] → TurnNode        // conversation DAG structure
  EntityNode → [RELATES_TO] → EntityNode // semantic relationship (typed)
  EntityNode → [INVALIDATES] → EntityNode // temporal evolution
  EntityNode → [IMPLEMENTS] → EntityNode  // code → concept traceability
  EntityNode → [CONSTRAINS] → EntityNode  // principle → decision
  EntityNode → [DEPENDS_ON] → EntityNode  // work item → work item
```

Critically: **turns and extracted entities are both nodes in the same graph.** There is no separate "conversation store" and "knowledge store." Every message, every tool call, every extraction result is a typed node. The `[EXTRACTED]` edge is the provenance link. The `[PARENT]` edge is the conversation branching structure.

Concrete cxdb type registry examples show how this works in practice:

```
com.plan.Principle      → { name, weight, rationale }
com.plan.Concept        → { label, layer, definition }
com.plan.Edge           → { source_id, target_id, edge_type, confidence }
com.plan.EdgeUpdate     → { edge_id, new_weight, reason }  // invalidates prior edge
com.plan.WorkItem       → { title, status, depends_on[] }
com.plan.ADR            → { title, context, decision, consequences[] }
com.plan.ReaderQuestion → { anchored_node_id, text, status }
```

Entity extraction is just appending turns with different type IDs. An agent that extracts a principle appends a `com.plan.Principle` turn. An agent that detects a new relationship appends a `com.plan.Edge` turn. A reader who pins a question appends a `com.plan.ReaderQuestion` turn. The graph grows uniformly — no special APIs, no separate stores.

The convergent graph model — where all contributions resolve to a single shared structure — has a parallel in Yegge's Beads system.[^26] Beads uses Dolt (a versioned SQL database with cell-level merge semantics) as its graph store, enabling branch-and-merge workflows on structured data rather than append-only growth. Where cxdb achieves convergence through append-only turns and invalidation edges, Dolt achieves it through SQL-native branching and three-way merge. The tradeoff: append-only is simpler and auditable (every state is reachable by replaying turns), but branch-and-merge is more expressive for parallel work (contributors work on branches and merge results). IntentNet Explorer's append-only model is a design choice, not the only option — Beads demonstrates the alternative.

***
## Part 3: Conversation as the Extraction Pipeline
### 3.1 The Conversation IS the Spec
There is no meaningful difference between "a long spec dropped as a first message" and "a conversation that grew into a spec over 40 messages." Both are a sequence of timestamped episodes. The extraction pipeline processes the corpus and builds the graph.

- **Spec-first flow**: graph grows deductively — extract what's already stated
- **Conversation-first flow**: graph grows inductively — system detects structural gaps and asks questions to fill them

The questions the system asks are the *missing edges made legible*. When the user answers them, they are drawing the graph through conversation.

This deductive/inductive distinction maps to what the StrongDM Factory calls **Shift Work** — the deliberate handoff between interactive and non-interactive modes. Spec-first (deductive) growth is non-interactive: the intent is fully articulated, hand it to an execution engine like Attractor (§6.2). Conversation-first (inductive) growth is interactive: intent is still forming, and the graph grows through human-agent dialogue. The plan graph records which mode produced each node, making the boundary between interactive and autonomous work visible. For readers interested in the Factory's framing, see [factory.strongdm.ai/techniques/shift-work](https://factory.strongdm.ai/techniques/shift-work).

Microsoft's HVE Core framework reinforces this from the opposite direction: its RPI workflow mandates that agents be *constrained from implementation during the research phase* — "AI can't tell the difference between investigating and implementing. When constrained from direct implementation, AI stops optimizing for plausible code and starts optimizing for verified truth."[^25] The constraint is structural, not advisory: each RPI phase runs in a separate context, producing persistent artifacts (files, not chat history) before handing off. This is Shift Work made concrete — phase boundaries are enforced context resets, and each phase's output is a typed artifact that the next phase consumes.
### 3.2 The Empty Graph State
When a user opens a new plan with one sentence, the viewer should not show a blank canvas. It should show:
- The 2-3 extracted nodes floating in space
- Explicit **unexplored regions** — implied concepts not yet articulated
- System-generated questions: "You mentioned an API — who are the consumers? What are the latency requirements?"

This is the STORM pre-writing phase applied to plan authoring: the system generates questions across multiple perspectives before the graph is dense enough to document.[^1]
### 3.3 GraphRAG as the Initial Indexer
When a long spec is provided, Microsoft GraphRAG provides the indexing pipeline:[^2]
1. Chunk text → extract entities and relationships per chunk via LLM prompts
2. Merge duplicate entities across chunks → weighted edges
3. Run Leiden community detection → hierarchical clusters
4. Generate community summaries bottom-up → each community gets an LLM-written summary
5. Answer global sensemaking questions against summaries via map-reduce

GraphRAG outperforms naive RAG specifically for "What are the main themes?" type questions — exactly what's needed when internalizing a plan.[^2]
### 3.4 Graphiti as the Temporal Memory Engine
Graphiti (open source, from getzep) provides the incremental temporal graph layer:[^3][^4]
- **Episode subgraph**: raw timestamped messages/events
- **Semantic entity subgraph**: extracted facts, continuously updated as new episodes arrive
- **Community subgraph**: dynamically clustered groups with LLM-generated summaries

Key feature: **bitemporal modeling** — every edge has both an event time (when it happened) and an ingestion time (when the system learned about it). When a reader's question resolves and updates an edge, the graph remembers why it changed, with provenance pointing back to the question turn.[^5]
### 3.5 Pre-Generated Documents Per Cluster
The plan viewer does not generate documents on demand. Documents are **pre-generated at index time** for every community cluster in the Leiden hierarchy:[^2][^6]
- Leaf community → 2-3 page deep-dive generated from nodes + edge narratives
- Mid community → synthesis of children's documents
- Root community → executive overview

When a reader navigates to a node and opens its page, they get the pre-generated document instantly. When a new turn invalidates an edge, only the affected leaf community documents regenerate, then bubble updated summaries up the hierarchy.

This Leiden hierarchy is an instance of what the StrongDM Factory calls a **pyramid summary** — reversible summarization at multiple zoom levels. Each level of the hierarchy is a different compression ratio of the same information: the leaf is the full-fidelity extraction, the mid-level is a lossy but navigable synthesis, the root is the executive compression. The pyramid is "reversible" because every summary node links back to the nodes it summarized — a reader can always drill down from the compressed view to the source. For readers interested in this pattern, see [factory.strongdm.ai/techniques/pyramid-summaries](https://factory.strongdm.ai/techniques/pyramid-summaries).

Beads takes a complementary approach to the compaction problem: rather than hierarchical summarization, it uses *semantic memory decay* — closed tasks are progressively summarized and their detail pruned, while open tasks retain full fidelity.[^26] This is compaction driven by task lifecycle rather than community structure, and the two approaches could compose: Leiden hierarchy for spatial compression, semantic decay for temporal compression.

The document for a node includes:
- `source_excerpt`: raw text it was extracted from
- `summary`: LLM-generated if source is fragmented
- `questions`: reader-pinned questions
- `edges_narrative`: LLM-generated sentence describing all connections in plain language
- `linked_nodes`: inline hyperlinks to related nodes that navigate the graph

***
## Part 4: The Visualization System
### 4.1 Two Navigation Verbs, Not One
Most graph viewers conflate two fundamentally different navigation operations. This viewer separates them:

**Zoom / Focus** (semantic zoom within a layer):
- Zoom out → community clusters as labeled bubbles
- Zoom in → individual nodes with properties
- This answers: "how much detail?"
- Interaction: scroll wheel, pinch gesture

**Dive / Surface** (layer traversal, Z-axis):
- Press a key while focused on a concept node → it "descends" and the Code layer rises
- You are now seeing all code symbols that implement this concept
- This answers: "what is this in terms of ___?"
- Interaction: keyboard layer shortcuts, context menu

The analogy is Fez and Miegakure: the same space has fundamentally different structure when viewed from different dimensional perspectives — rotating the world reveals paths that didn't exist before. Layer traversal is a dimensional perspective shift. The node is constant; the layer determines which edges are visible.
### 4.2 Semantic Zoom Levels Per Layer
Each layer has its own LOD (level of detail) representation:

| Zoom Level | What Renders | Analogy |
|---|---|---|
| **Universe** | Community clusters as labeled force-directed bubbles | City overview, district heat maps |
| **District** | Concept subgraph — a domain area and its edges | Neighborhood, road network |
| **Block** | Single node with direct edges visible | A building and its connections |
| **Street** | Node properties, linked code symbols, pinned questions | Inside a building |
| **Citizen** | A specific code symbol, one commit, one resolved question | One person's activity |

Each level is a **different representation**, not just a different scale. A community cluster at Universe renders as a labeled bubble. The same cluster at Block renders as a card with metadata. The same cluster at Citizen renders as a prose document with inline links.

Each zoom level is a different compression ratio of the same underlying information — the same principle behind pyramid summaries (§3.5). Universe is the highest compression; Citizen is lossless. The semantic zoom stack is the pyramid summary made interactive.
### 4.3 The Multi-Layer 3D Stack (2.5D)
The five semantic layers are spatially separated in Z. Each layer is its own 2D graph on its own plane. Inter-layer edges appear as vertical connectors between planes. This makes traceability chains visually obvious: a principle node at the top connects vertically through concept → work item → decision → code symbol at the bottom. A broken vertical chain is a visible gap.

The interaction model: **2.5D** — you inhabit one layer at a time in 2D, with inter-layer edges as faint vertical connectors that glow on hover. The "lift to 3D" gesture shows the full stack orientation for orientation, then "settles" back to 2D for work. Think Google Maps 3D terrain vs. flat mode: 3D orients, 2D navigates. The dimensional shift is inspired by how games like Fez use perspective rotation as a core mechanic, not just a camera mode — the shift itself reveals structure.

Crucially: **a node's visible edges are filtered by the currently active layer pair.** The same node viewed through the Decisions layer shows ADRs that affected it. Viewed through the Code layer, it shows implementations. The layer you inhabit determines which edges are visible.
### 4.4 Node Page View (The Readable Thing)
Clicking a node opens a **page**, not a tooltip. The page is:
- The pre-generated cluster document or source prose section for this node
- Inline links to related nodes (clicking navigates the graph and centers on that node)
- Questions pinned to this node (open and resolved)
- Code symbols that implement it (if any)
- Decisions that affected it
- The `edges_narrative` — an LLM sentence describing all connections in plain language

The graph is the map. The page is the territory. Both modes share navigation: from graph, click node → open page. From page, click a linked concept → jump to it in graph and center viewport.
### 4.5 The Viewer Is Also a STORM Session
The interaction model mirrors Stanford STORM's Co-STORM approach: the mind-map/graph on the left, the document on the right, the conversation in the middle. For the plan viewer:[^1]
- **Left**: the graph (semantic zoom canvas)
- **Right**: pre-generated document for currently focused node/cluster
- **Bottom/middle**: the conversation — questions, annotations, clarifications

Every question typed in the conversation is a turn in the graph. If the answer changes an edge, affected documents regenerate. The document on the right is always a live reflection of the current graph state for that cluster — not a static export.
### 4.6 Reader-Authored Understanding
Research on concept mapping shows that the *act of constructing* a map produces better understanding than reading, because it forces externalization of relationships and resolution of ambiguities. The viewer supports:[^7][^8]

- **Reader-authored concept maps**: the reader draws their own understanding of the plan's concepts, then diffs it against the author's model. Gaps = gaps in understanding.
- **Annotation as graph construction**: not just "add a comment" but "claim this node means X, connect it to Y with edge type Z."
- **Personal view state**: each reader's exploration path, questions, and annotations are their own sensemaking session — a temporal overlay on the author's graph, same node IDs, different provenance.

***
## Part 5: Code Mapping and the Review Loop
### 5.1 The Code Symbol Layer
At commit time, the code mapping pipeline:
1. **AST parse the diff** — Tree-sitter parses changed files, produces a symbol graph delta (new/deleted/modified nodes)
2. **Merge delta into plan graph** — new/modified symbols become nodes; LLM infers edge type (`implements`, `violates_constraint`, `extends_concept`)
3. **Unconnected symbol detection** — any code symbol with no edge to the plan graph is flagged as a PR review trigger
4. **Intent drift detection** — a symbol previously connected to concept X is now semantically closer to concept Y (cosine similarity). Flag as potential scope drift.
### 5.2 Code Review as Outcome Review
The PR is not a diff of code. It is a diff of the **code-to-plan traceability graph**. Three review signals:

- **Connected symbols**: "This PR modifies `AuthService.validateToken()` which implements concept `[Identity Verification]` and satisfies ADR-004. Consistent with principle `stateless auth`."
- **Unconnected symbols**: "This PR adds `utils/tempFix.js` — no plan connection. Author must link it to an existing concept or create a new one and justify it."
- **Edge violations**: "This commit creates dependency `PaymentModule → UserModule`. The plan graph shows this edge should go the other direction. Possible architectural violation."

Unconnected symbols are not a style violation. They are a **semantic gap** in the traceability graph and are a PR blocker. This can be enforced as a CI check.

***
## Part 6: The Technical Stack
### 6.1 Storage: The Unified Turn + Entity Graph
**cxdb** (StrongDM, Rust, open source) is an append-only turn DAG with a TCP binary protocol and HTTP gateway. Its type registry uses reverse-domain notation and stores typed blobs against content-addressed storage.[^9][^10]

cxdb must be **embedded as a library crate**, not run as a separate server. For a local-first native desktop experience, running a separate database process is incoherent — it introduces IPC overhead, deployment coordination, and a network hop that has no justification when the storage engine and renderer share the same address space. Embedding is not a pragmatic shortcut; it is the only architecture consistent with the design intent. The Bevy binary links cxdb as a Rust crate, giving direct in-process access to the turn DAG with zero serialization cost.

The key insight: cxdb's type system is an **open registry**. You define custom types:
- `com.planviewer.ConceptNode`
- `com.planviewer.TypedEdge`
- `com.planviewer.CommunityCluster`
- `com.planviewer.ADR`

Extraction agents appending extracted entities are just appending turns with different type IDs. **Turns and entities are the same graph** — the `[EXTRACTED]` edge is the provenance link. There is no separate knowledge store.
### 6.2 Execution Visibility: Attractor's DAG-of-Phases
Attractor (StrongDM, open source, 20+ implementations) is a non-interactive coding agent structured as a DAG of phases. Each node is a development phase with a core prompt — Implement, Identify, Optimize, Validate — and edges are natural-language conditions evaluated by the LLM. The DAG is deterministic (same graph, same traversal given the same conditions), observable at every node transition, resumable from any checkpoint, and composable (sub-DAGs nest inside parent phases).

The DAG-of-phases pattern is not unique to Attractor. Microsoft's HVE Core implements a parallel version — its RPI (Research → Plan → Implement → Review) workflow is a four-phase pipeline where each phase has a specialized agent, produces typed artifacts, and mandates context isolation between phases.[^25] The pattern is the same: decompose agentic work into observable, sequential phases with explicit handoff points. Attractor and RPI differ in their edge semantics (natural-language conditions vs. artifact-based handoff) but share the property that IntentNet Explorer cares about: every phase transition is an observable event that can be represented as a graph edge.

**The connection to IntentNet Explorer:** Attractor's DAG is a subgraph of the plan graph. Each phase node is a `com.plan.AttractorPhase` turn in cxdb. Each edge traversal is a `com.plan.AttractorTransition` turn. IntentNet Explorer can visualize the agent's execution path through the DAG — which phases completed, which edges were taken, where the agent is right now. The Attractor DAG lives inside the Work Items layer (§2.1) as a special case: work items that an agent executes autonomously.

**The Shift Work connection:** The StrongDM Factory describes a technique called Shift Work — the deliberate handoff between interactive and non-interactive modes of development. Attractor runs when intent is complete (non-interactive mode). IntentNet Explorer is where intent becomes complete (interactive mode). The handoff point between the two modes is visible in the graph: nodes produced during conversation carry interactive provenance; nodes produced by Attractor carry autonomous provenance. The graph tracks which mode produced each node. For readers interested in the Factory's execution model, see [factory.strongdm.ai/products/attractor](https://factory.strongdm.ai/products/attractor) and [factory.strongdm.ai/techniques/shift-work](https://factory.strongdm.ai/techniques/shift-work).

GasTown provides a third implementation of the DAG-of-phases pattern through its Molecules and Formulas system.[^27] A Molecule is a reusable workflow template — a named sequence of phases with typed inputs and outputs. A Formula is a composed pipeline of Molecules. Where Attractor's DAG is a single predetermined execution path and RPI is a fixed four-phase pipeline, GasTown's Molecules are composable and reusable: the same Molecule can appear in multiple Formulas, and new Formulas can be defined without modifying existing ones. This is the workflow templating dimension that IntentNet Explorer currently lacks — the ability to define, share, and compose execution patterns rather than hardcode them.
### 6.3 Provenance: The Identity Design Space
Every node in the plan graph needs a "who." A human author, a code agent, an extraction pipeline, a reader annotating a concept — each contributes nodes and edges, and provenance without identity is incomplete. The *principle* is settled: identity must be decoupled from authentication mechanism, evidence-based rather than secret-based, and unified across human and agent actors. The *implementation* is an open design space with multiple viable candidates:

- **Verifiable Credentials (W3C VCs + DIDs)** — The federation-first option. VCs are cryptographically signed, portable across organizational boundaries, and support selective disclosure. A DID (Decentralized Identifier) anchors identity without requiring a central registry. If IntentNet Explorer's plan graphs ever need to span organizations (federated subgraph subscription, cross-team sensemaking), VCs provide the identity substrate. The tradeoff: more complex to bootstrap for single-team use.
- **StrongDM ID** — Evidence-based attestation replaces shared secrets. Agents register programmatically, and identity is tied to what an agent demonstrably is (platform attestation), not what secret it knows. Agents and humans share the same token format. The Factory demonstrates a coherent stack where identity, storage, and execution are designed together. See [factory.strongdm.ai/products/strongdm-id](https://factory.strongdm.ai/products/strongdm-id).
- **GasTown's `rig/role/name` model** — Per-action attribution at the granularity of individual operations.[^27] Every action in GasTown carries a `rig/role/name` triple that identifies not just *who* but *in what capacity* the action was taken. This is finer-grained than most identity systems: the same agent acting as a Witness vs. acting as a Crew member produces differently attributed nodes.
- **Wasteland's DoltHub handles** — Portable identity across marketplace instances.[^28] Wasteland's identity model is designed for federation from the ground up: a DoltHub handle is an identity that travels across Wasteland instances, carrying reputation stamps with it. The "you cannot write in your own yearbook" principle ensures reputation is always externally attested.
- **Git author** — The simplest option. Every extraction is attributed to a git author identity. Adequate for single-team, single-repo use but lacks attestation, role granularity, and federation.

The connection to IntentNet Explorer: The `[EXTRACTED]` provenance edge gains an authenticated author — not just "extracted by pipeline" but "extracted by agent X, attested by platform Y, in role Z, at time T." Reader annotations carry identity, enabling identity-scoped sharing. Agent-generated nodes carry attestation, enabling trust-tiered visualization — a reader can filter the graph to show only nodes from trusted sources. Wasteland's multi-dimensional stamp model[^28] adds a reputation dimension: identity tells you *who*; stamps tell you *how reliable*. The plan graph may eventually need both.
### 6.4 Sync Layer: Fluid Framework
Microsoft's Fluid Framework provides real-time multi-client sync. Fluid uses a central sequencer (Azure Fluid Relay or self-hosted) to order ops and broadcast to all clients. Clients apply ops optimistically and reconcile on sequence number arrival. `waitSequenceNumber()` gives per-operation choice between optimistic and confirmed-write semantics: human annotations (pinned questions, reader notes) apply optimistically for instant feedback, while extraction results that downstream agents depend on use explicit sync points to guarantee all clients see a consistent graph state before acting on it.

Fluid's persistence contract maps to cxdb:
- **Op storage** → cxdb's append-only turn log (each Fluid op is a cxdb turn)
- **Summary storage** → periodic snapshot turns (`com.fluid.Summary` type) with blob CAS reference

Fluid handles the **real-time interactive layer** — presence, viewport sync between collaborating readers, draft annotations before commit. cxdb handles **durable permanent storage**. When all clients disconnect, state is reconstructed by replaying cxdb from the last summary turn.
### 6.5 Rendering: Bevy (Rust ECS)
**Bevy** is a Rust game engine with an Entity-Component-System architecture. It is the rendering choice for the plan viewer because:

- **ECS maps directly to the plan graph**: entities are nodes, components are properties, systems are graph operations. The plan graph *is* the ECS world.
- **Same language as cxdb**: both Rust, enabling a single binary that embeds the storage engine as a library crate (no IPC, no network hop for local use)
- **Code-agent native**: all scene state is Rust data — no hidden editor state, no serialized binary scenes, no GUI interactions required. Agents generate Rust components and systems directly. The absence of an editor is a feature, not a limitation: there is no opaque editor format to reverse-engineer, no click-to-configure workflow to automate, no visual-only state that an agent cannot inspect. Every entity, component, and system is code — readable, diffable, and generable by any agent with access to the Rust type definitions.
- **ECS used outside games**: confirmed pattern for non-game applications (circuit simulators, etc.)
- **Text-based project structure**: every scene element is in version-controlled Rust/TOML files — diffable, git-committable, LLM-readable

ECS concepts mapped to the plan viewer:

| ECS Concept | Plan Viewer Mapping |
|---|---|
| Entity | A plan graph node (concept, work item, ADR, code symbol, turn) |
| Component | Properties: `NodeLabel`, `PlanLayer`, `Position3D`, `ClusterMembership`, `ValidFrom` |
| Marker component | `Selected`, `Expanded`, `NeedsLayout`, `QuestionPinned`, `Orphaned` |
| System | Layout algorithm, extraction pipeline, render pass, click handler, ingest system |
| Resource | `CxdbHandle`, `ActiveLayer`, `CameraState`, `FluidSyncState` |
| Event | `TurnCommitted`, `NodeClicked`, `LayerChanged`, `ClusterExpanded` |

The single-binary architecture:

```rust
fn main() {
    App::new()
        .add_plugins(DefaultPlugins)
        .add_plugins(CxdbPlugin)       // embedded turn store
        .add_plugins(PlanGraphPlugin)  // entity extraction, graph queries
        .add_plugins(VisualizerPlugin) // 3D scene rendering, semantic zoom
        .add_plugins(FluidSyncPlugin)  // real-time multi-client sync
        .run();
}
```
### 6.6 Deployment Model
This is a **native desktop experience** designed for consoles, handhelds, and PCs — inspired by RTS video games, not web applications. It is not a browser target. Bevy is chosen because this is a game-stack-class visualization experience, not because it is a pragmatic compromise with a game engine. The rendering fidelity, input model (keyboard + mouse + gamepad), and performance profile are those of a shipped game, not an Electron wrapper or a canvas widget.

The deployment implication: a single compiled binary per platform. No installer coordinates a database, a web server, and a frontend build. The user downloads one artifact and runs it. cxdb is embedded. Fluid sync connects peer-to-peer or via a relay for multi-reader sessions. Everything else is in-process.

### 6.7 View Serialization: JSON Canvas + Extended Schema
JSON Canvas (Obsidian, MIT licensed) is the interchange format for materialized graph views. It is plain JSON, git-friendly, LLM-writable, and renderer-agnostic. The plan viewer extends the base spec with custom node/edge properties for typed edges and layer membership.

JSON Canvas is a **view materialization format**, not the source of truth. The unified graph (cxdb + Bevy ECS) is the source. A graph query produces a JSON Canvas file. Multiple queries produce multiple canvas files for different views, all synchronized from one underlying model.
### 6.8 The Extraction Pipeline
The extraction pipeline is a sequence of operations triggered by new cxdb turns. It can be implemented as:
- A Bevy system in the same process
- A Cloudflare Worker triggered by turn events
- Any async queue consumer

The pipeline is **engine-agnostic** — what matters is the operations, not the runtime. The operations:

```
new turn arrives in cxdb
    ↓
chunk if needed (for long spec ingestion)
    ↓
LLM: extract entities + typed edges (GraphRAG-style prompts)
    ↓
merge into graph (resolve duplicates, set valid_from/valid_to)
    ↓
detect affected Leiden communities
    ↓
regenerate affected leaf cluster documents
    ↓
bubble updated summaries up hierarchy
    ↓
write entity nodes + community summary nodes as new turns to cxdb
    ↓
Bevy ECS picks up new turns → spawns/updates entities → rerenders
```

The pipeline's engine-agnostic design reflects the Attractor philosophy: define the operations as a pattern document, then bring your own agentic loop to execute them. The pipeline spec is an NLSpec — any agent that can read the operation sequence and call the right APIs can run it.

***
## Part 7: Reference Systems and Prior Art
### 7.1 Systems Worth Studying
| System | What It Contributes |
|---|---|
| **C4 Model** | Four zoom levels for software architecture (Context, Container, Component, Code). The zoomability pattern.[^11][^12] |
| **arc42** | 12-section architecture documentation template. Formal vocabulary for constraints, quality attributes, risks.[^13][^14] |
| **GitHub SpecKit** | The OG spec-driven development framework. Constitution model (9 immutable articles constraining all downstream decisions), 6-phase workflow (Constitution → Specify → Plan → Tasks → Implement → Verify), bidirectional feedback loop (production metrics → spec updates → code regeneration), template-driven quality (preventing premature implementation, forcing uncertainty markers), 25+ agent integrations, MAQA multi-agent QA with parallel worktrees. The "inversion": code serves specs, not the other way around. See [github/spec-kit](https://github.com/github/spec-kit).[^15][^16] |
| **HVE** | The Hypervelocity Engineering philosophy and framework (Mike Lanzetta). Intent engineering, plan as agent constitution, "separable flows of effort" as architectural seams, shift work between interactive and non-interactive modes. The conceptual foundation that HVE Core implements. See LinkedIn articles.[^17][^18] |
| **HVE Core (Microsoft)** | Microsoft's open-source implementation of HVE as `microsoft/hve-core`. 9-stage AI-assisted project lifecycle (Setup → Discovery → Product Definition → Decomposition → Sprint Planning → Implementation → Review → Delivery → Operations) crossed with a 9-role matrix. RPI (Research → Plan → Implement → Review) workflow with context isolation between phases. Type transformation pipeline: `Uncertainty → Knowledge → Strategy → Working Code → Validated Code`. Key insight: "AI can't tell the difference between investigating and implementing." Collections for project organization and `.copilot-tracking/` directory for state persistence.[^25] |
| **Beads (Yegge)** | Dependency-aware task graph with nested `epic.task.subtask` structure and 4 typed link types. Dolt-backed versioned SQL store with cell-level merge semantics. Atomic claim operations (contributor vs. maintainer roles). Semantic memory decay for compaction (closed tasks progressively summarized). `bd ready` surfaces unblocked tasks for agent claim. CLI + JSON output optimized for agent legibility rather than human spatial navigation.[^26] |
| **GasTown (Yegge)** | Full multi-agent coordination taxonomy: persistent Crew, ephemeral Polecats, Witness/Deacon supervision, Mayor governance. Convoy-bundled beads across rigs. Propulsion Principle (agents make local decisions, supervision handles escalation). `rig/role/name` per-action attribution. Molecules/Formulas for composable workflow templates. Severity-based escalation routing. Git-backed hooks + `.beads/` state. Highway Operations Protocol for planned federation.[^27] |
| **Wasteland (Yegge)** | Marketplace dynamics for agent work. Multi-dimensional stamp-based reputation ("you cannot write in your own yearbook"). Portable identity via DoltHub handles across instances. Wanted board with fractal decomposition (Post → Claim → Done → Stamp lifecycle). MVR (Minimum Viable Reputation) protocol for cross-instance trust. Dolt + DoltHub as federated data substrate. No central coordination — pure marketplace economics.[^28] |
| **Microsoft GraphRAG** | Community detection + pre-generated summaries. The indexing pipeline for long specs.[^2][^6] |
| **Graphiti (getzep)** | Temporal knowledge graph with bitemporal edges. The incremental memory layer.[^3][^4] |
| **Stanford STORM / Co-STORM** | Document as emergent output of a structured conversation. The authoring model.[^1] |
| **cxdb (StrongDM)** | Append-only turn DAG with extensible type registry. The unified graph store.[^9][^10] |
| **StrongDM Software Factory** | "Seed → Validation Harness → Feedback Loop. Tokens are the fuel." The agentic loop that IntentNet Explorer provides sensemaking for. The Factory builds; IntentNet Explorer makes the build legible. |
| **Attractor (StrongDM)** | DAG-of-phases execution engine — deterministic, observable at every node transition, resumable, composable. 20+ open-source implementations. Defines *what* the agentic loop does; the agent decides *how*. See [factory.strongdm.ai/products/attractor](https://factory.strongdm.ai/products/attractor). |
| **StrongDM ID** | Identity for humans, workloads, and AI agents. Evidence-based attestation replaces shared secrets. Unified trust model: agents and humans share the same token format. One candidate in the identity design space (§6.3). See [factory.strongdm.ai/products/strongdm-id](https://factory.strongdm.ai/products/strongdm-id). |
| **Digital Twin Universe (StrongDM)** | Behavioral clones enabling scenario validation at scale. DTU enables the Factory's validation harness to run scenarios against digital twins rather than production systems — relevant to how IntentNet Explorer could visualize scenario coverage as a traceability layer. |
| **Fluid Framework (Microsoft)** | Real-time multi-client sync via central sequencer + optimistic local apply. |
| **Visual Studio Code Map** | Discrete expand/collapse semantic zoom, show-related-on-demand, validate-against-intended-architecture. Interaction model reference. |
| **Arena3Dweb** | Browser-based 3D multilayer network visualization. Parallel planes per layer, inter-layer connectors.[^19] |
| **Zachman Framework** | 6×6 matrix of stakeholder viewpoints × interrogatives. The same plan rendered differently for different audiences.[^20][^21] |
| **ADRs (Architecture Decision Records)** | Canonical format for capturing why decisions were made. One ADR triggers cascading downstream ADRs.[^22][^23] |
### 7.2 Key Research Findings
- Concept maps produce better functional system understanding than verbal explanation — the act of *constructing* a map externalizes ambiguities[^7][^8]
- GraphRAG outperforms naive RAG for global sensemaking queries ("what are the main themes?")[^2]
- 3D graph navigation increases cognitive load compared to 2D for abstract data due to occlusion and depth perception failure — 2.5D (interact in 2D, orient in 3D) is the research-validated compromise[^19]
- Traceability link recovery (TLR) between documentation and code achieves F1=0.98 for model-to-code linking and F1=0.82 for doc-to-code — the plan graph as intermediate model improves both[^24]

***
## Part 8: Open Questions and Design Tensions
These are the unresolved questions from the design conversation. An agent brainstorming partner should engage with these directly:

1. **Authoring vs. reading affordances**: The system is designed primarily for plan *readers* (who don't control the source). How do reader annotations coexist with author updates without conflict? Reader annotations are a temporal overlay on the author's graph — same node IDs, different provenance — but what happens when an author deletes a node a reader has annotated?

2. **Gap detection vs. question fatigue**: The system asks questions to fill structural gaps (missing edges, orphaned concepts). At what density does this become noise? What is the right signal threshold for surfacing a gap vs. suppressing it?

3. **Typed edge schema evolution**: The extraction prompts define an edge type ontology. As understanding of the domain grows, the ontology evolves. How do edges typed under the old schema get retroactively re-evaluated? Do you re-extract the full corpus or handle schema migration incrementally?

4. **Layout stability during graph growth**: When a new cluster document is pre-generated and new nodes appear, how do you maintain spatial memory for the reader? The expand-in-place pattern from Visual Studio Code Map is the reference, but implementing it with a force-directed layout engine is non-trivial.

5. **Temporal dimension**: All the frameworks above are largely static. A plan evolves. A plan viewer that shows how the plan changed over time and what triggered each change is essentially unsolved. cxdb's bitemporal model gives you the data; the visualization of temporal evolution is unexplored.

6. **Agent-legibility vs. human-legibility**: At HVE-scale velocity, plans must be legible to AI agents. The same graph model that serves a human browser must be queryable by an agent. This constrains the data model (no purely spatial/visual properties that have no semantic counterpart).

7. **Seams as a visualization primitive**: HVE uses "separable flows of effort" as a core architectural concept. How do you visually represent seams — places where independent work can be parallelized or delegated — in the graph? No existing visualization type handles this well.

8. **cxdb as library crate exposure**: The design requires cxdb embedded as a Rust library crate (see §6.1). If the upstream project only ships a binary, a fork or upstream contribution is needed to expose the storage engine as a linkable crate. This is a known cost, not a blocker — the architectural decision to embed is settled.

9. **The spec that emerges**: If the plan is emergent documentation of a conversation (root community document = executive summary, leaf community documents = detailed sections), what is the canonical "export" format? PDF? markdown? JSON Canvas? All three?

10. **Multi-reader session merging**: If two readers build independent sensemaking sessions (different questions, different annotations), can those sessions be merged? What is the conflict resolution strategy when two readers have contradictory annotations on the same node?

11. **The coordination gap** — IntentNet Explorer has Fluid Framework for sync but no concept of agent roles, supervision, or lifecycle. GasTown has a complete role taxonomy (Mayor → Deacon → Witness → Crew → Polecats); HVE Core has a 9-role × 9-stage matrix; SpecKit's MAQA runs parallel agents in isolated worktrees. What coordination model should IntentNet Explorer adopt, and does it need its own or can it visualize coordination happening in external systems?

12. **Work decomposition semantics** — SpecKit's Constitution → Spec → Plan → Tasks is a 4-layer hierarchy with Phase -1 gates. Beads has nested epic.task.subtask with 4 typed link types. IntentNet Explorer's Work Items layer has only `[DEPENDS_ON]` edges — no hierarchy, no batching, no claim semantics. What decomposition structure does the plan graph need?

13. **Reputation and trust as graph properties** — Wasteland's multi-dimensional stamps ("you cannot write in your own yearbook"). SpecKit's constitutional compliance gates (specs must pass Phase -1 checks before implementation). IntentNet Explorer mentions "trust-tiered visualization" in one sentence. What does a trust model look like when applied to graph nodes — can a node's trustworthiness be computed from its provenance chain?

14. **Federation model** — Wasteland's MVR (Minimum Viable Reputation) protocol. GasTown's Highway Operations Protocol. IntentNet Explorer is implicitly single-instance. What does it mean for plan graphs to federate — can a team subscribe to a subgraph from another team's plan, with identity and trust traveling across the boundary?

15. **Graph-level compaction** — Beads' semantic memory decay progressively summarizes closed tasks. The Leiden hierarchy provides spatial compression. But the graph itself grows unbounded. What is the compaction strategy — temporal decay, archival tiers, or explicit pruning?

16. **Semantic conflict resolution** — The append-only model avoids write conflicts but not semantic conflicts: two extractions can produce contradictory claims about the same concept. Wasteland's stamp-based validation model suggests extraction results need external validation. What is the resolution model — voting, authority-based, or human arbitration?

17. **Workflow templating** — GasTown's Molecules/Formulas enable composable, reusable workflow definitions. SpecKit's templates and presets standardize quality patterns. IntentNet Explorer's extraction pipeline is hardcoded. Should the plan graph support user-defined extraction and processing workflows?

18. **The bidirectional feedback loop** — SpecKit explicitly models production metrics → spec updates → code regeneration with concrete commands (`/speckit.verify`). IntentNet Explorer's feedback loop (§1.3) is conceptual. How does the plan graph close the loop from deployed code back to intent?

19. **Attractor vs. GasTown execution modes** — These represent opposite ends of the intent-completeness spectrum. The plan graph should capture which philosophy produced each node. How does the graph represent the transition from exploratory (GasTown-mode) to deterministic (Attractor-mode) execution? Is there an "intent completeness" signal?

20. **SpecKit's constitutional model as graph constraints** — SpecKit's 9 immutable articles constrain all downstream decisions. IntentNet Explorer has an Axioms/Principles layer (§2.1) but no enforcement mechanism. Should principles in the graph be *enforceable constraints* (like SpecKit's Phase -1 gates) rather than passive annotations? What does "constitutional compliance checking" look like for a plan graph?

21. **Identity implementation: VCs vs. provider-specific** — What does the identity stack look like when federation is first-class? Can IntentNet Explorer define an identity *protocol* rather than choosing a single provider?

22. **The exploration-to-production spectrum** — How does the plan graph represent the transition from GasTown-mode to Attractor-mode? Is there an "intent completeness" signal?

23. **Wasteland as an economic layer** — Does the plan graph need an economic dimension — cost, payment, validation pricing?

24. **SpecKit's constitutional model as a graph constraint system** — SpecKit's 9 immutable articles constrain all downstream decisions. IntentNet Explorer has an Axioms/Principles layer (§2.1) but no enforcement mechanism. Should principles in the graph be *enforceable constraints* (like SpecKit's Phase -1 gates) rather than passive annotations? What does "constitutional compliance checking" look like for a plan graph?

***
## Part 9: The System in One Picture
```
Conversation (any length, any starting point)
        ↓
   cxdb Turn DAG
   (append-only, typed nodes, content-addressed blobs)
        ↓
   Extraction Pipeline
   (GraphRAG for bulk, Graphiti for incremental)
   → entity nodes, typed edges, community clusters
   → pre-generated cluster documents
        ↓
   Unified Plan Graph (cxdb + Bevy ECS)
   Five layers: Axioms | Concepts | Work Items | Decisions | Risks
   Plus: Code Symbol layer (from AST, at commit time)
        ↓
   Bevy Renderer
   (Semantic zoom within layers, Dive/Surface between layers)
   (2.5D multilayer stack)
   (Node page view with pre-generated documents + inline links)
        ↓
   Reader Interaction
   (Question capture → new turns → graph updates → document regeneration)
   (Reader-authored concept maps as sensemaking sessions)
   (Fluid sync for multi-reader real-time presence)
        ↓
   Code Review Loop (CI check)
   (Symbol graph delta at commit → unconnected symbols = PR blocker)
   (Intent drift detection via embedding similarity)
```

---

## Part 10: Subsystem Decomposition and Cross-System Analysis

### 10.1 Named Subsystems

Eight systems compared across nine subsystem dimensions. Each system is a separate entity from a different organization or author — they are never combined.

| Subsystem | IntentNet Explorer | SpecKit | StrongDM Factory | HVE | HVE Core | Beads | GasTown | Wasteland |
|---|---|---|---|---|---|---|---|---|
| **Graph Store** | cxdb (append-only turn DAG) | Git-based markdown artifacts (spec.md, plan.md, tasks.md) | cxdb | Not specified | `.copilot-tracking/` directory | Dolt (versioned SQL, cell-level merge) | Git-backed hooks + `.beads/` | Dolt + DoltHub |
| **Intent Model** | 5-layer semantic graph (Axioms→Concepts→Work Items→Decisions→Risks) | Constitution → Spec → Plan → Tasks (4-layer hierarchy) | Seed → Harness → Feedback Loop | Plan as agent constitution; separable flows of effort | 9-stage lifecycle crossed with role matrix | Dependency-aware task graph (epic.task.subtask) | Convoy-bundled beads across rigs | Wanted board with fractal decomposition |
| **Identity** | Open question — principles settled, implementation not (VCs, DIDs, StrongDM ID all candidates) | Not explicit (git author) | StrongDM ID (attestation-based) | Not specified | Not specified | Git author + hash-based IDs | `rig/role/name` per-action attribution | DoltHub handles, portable across instances |
| **Trust/Reputation** | Brief mention of "trust-tiered visualization" | Constitutional compliance gates (Phase -1 checks) | Not explicit | Not explicit | Not explicit | Not explicit | Witness supervision; escalation severity routing | Multi-dimensional stamps ("you cannot write in your own yearbook") |
| **Execution Model** | Visualizes others' execution; no execution engine of its own | 6-phase workflow: Constitution→Specify→Plan→Tasks→Implement→Verify | Attractor DAG (deterministic, single-agent, phase-based) | Intent engineering; separable flows enable delegation | RPI pipeline (Research→Plan→Implement→Review); context isolation between phases | `bd ready` surfaces unblocked tasks; agents claim and execute | Propulsion Principle; Mayor→Deacon→Witness→Crew/Polecats hierarchy | Post→Claim→Done→Stamp lifecycle |
| **Agent Coordination** | Fluid Framework (sync only, no coordination model) | 25+ agent integrations; MAQA multi-agent QA with parallel worktrees | Single-agent per Attractor DAG | Not specified (delegated to "flows of effort") | Role-based (9 roles × 9 stages matrix) | Atomic claim operations; contributor vs. maintainer roles | Full taxonomy: persistent Crew, ephemeral Polecats, Witness/Deacon supervision | No central coordination — marketplace dynamics |
| **Compaction** | Leiden hierarchy + pyramid summaries | Not explicit (git history is the archive) | Not explicit | Not explicit | Not explicit | Semantic memory decay (summarize closed tasks) | Not explicit | Not explicit |
| **Federation** | Not addressed | Not addressed | Not explicit | Not specified | Not addressed | Not addressed (single-repo) | Highway Operations Protocol (planned) | Core design: portable identity + MVR protocol across instances |
| **Sensemaking Surface** | **Primary focus** — Bevy renderer, semantic zoom, 2.5D stack, node page view | Markdown artifacts; VS Code extension for visual orchestration | Not addressed (agents consume directly) | Not addressed | VS Code Copilot Chat integration | CLI + JSON output (agent-legible, not human-spatial) | CLI + `gt` commands | CLI + DoltHub web UI |

### 10.2 Radar Comparison Chart

Each system scored on 8 dimensions (0–5 scale). No system covers all dimensions.

**Dimensions**: Intent Formalization, Execution Observability, Multi-Agent Coordination, Identity & Attribution, Trust & Reputation, Federation, Human Sensemaking, Context Management.

| System | Intent | Observability | Coordination | Identity | Trust | Federation | Sensemaking | Context |
|---|---|---|---|---|---|---|---|---|
| **IntentNet Explorer** | 5 | 3 | 1 | 2 | 1 | 0 | 5 | 4 |
| **SpecKit** | 5 | 2 | 2 | 1 | 3 | 0 | 2 | 1 |
| **StrongDM Factory** | 3 | 4 | 1 | 4 | 1 | 0 | 0 | 2 |
| **HVE** | 4 | 2 | 2 | 1 | 1 | 0 | 1 | 1 |
| **HVE Core** | 4 | 3 | 3 | 1 | 2 | 0 | 2 | 1 |
| **Beads** | 3 | 2 | 3 | 2 | 1 | 0 | 1 | 4 |
| **GasTown** | 2 | 4 | 5 | 5 | 3 | 2 | 1 | 2 |
| **Wasteland** | 2 | 1 | 1 | 4 | 5 | 5 | 1 | 1 |

**What the chart reveals**: IntentNet Explorer's unique strength is sensemaking + intent formalization. Its glaring gaps: coordination, identity, trust, federation. GasTown's unique strength: coordination + identity. Wasteland's: federation + trust. SpecKit's: intent formalization + trust (via constitutional gates). The composite system — if these could be layered — would cover all eight dimensions.

### 10.3 Design Critique: What IntentNet Explorer Doesn't Have (Yet)

Nine specific critiques drawn from cross-system analysis:

1. **No multi-agent coordination model.** GasTown has a complete role taxonomy; HVE Core has a 9-role × 9-stage matrix; SpecKit's MAQA extension runs parallel agents in isolated worktrees. IntentNet Explorer has Fluid Framework sync but no concept of agent roles, supervision, or lifecycle.

2. **No work decomposition semantics.** SpecKit's Constitution → Spec → Plan → Tasks is a 4-layer hierarchy with Phase -1 gates. Beads has nested epic.task.subtask with 4 typed link types. IntentNet Explorer's Work Items layer has only `[DEPENDS_ON]` edges — no hierarchy, no batching, no claim semantics.

3. **No reputation or trust model.** Wasteland's multi-dimensional stamps. SpecKit's constitutional compliance gates (specs must pass Phase -1 checks before implementation). IntentNet Explorer mentions "trust-tiered visualization" in one sentence.

4. **The identity layer is framed too narrowly.** §6.3 has been reframed as an open design space: Verifiable Credentials (W3C, federable), DIDs, GasTown's `rig/role/name`, Wasteland's DoltHub handles, StrongDM ID. The *principle* (decouple AuthN, evidence-based) is settled; the *implementation* is wide open.

5. **No federation model.** Wasteland's MVR. GasTown's Highway Operations Protocol. IntentNet Explorer is implicitly single-instance.

6. **No graph-level compaction.** Beads' semantic memory decay. The graph itself grows unbounded.

7. **No conflict model beyond append-only.** Semantic conflicts (contradictory extractions) need resolution — Wasteland's stamp-based validation model suggests extraction results need external validation.

8. **No workflow templating.** GasTown's Molecules/Formulas. SpecKit's templates and presets. IntentNet Explorer's extraction pipeline is hardcoded.

9. **SpecKit's bidirectional feedback loop is more developed.** SpecKit explicitly models production metrics → spec updates → code regeneration. IntentNet Explorer's feedback loop (§1.3) is conceptual; SpecKit has concrete commands (`/speckit.verify`) that close the loop.

### 10.4 Two Philosophies of Agent Execution: Attractor vs. GasTown

**Attractor: Deterministic Production from Complete Intent**
- Assumes intent is *complete* before execution begins
- Single-agent, predetermined phase sequence; DAG is a specification
- Optimized for: repeatable, auditable, consistent production runs
- Failure mode: intent was incomplete → garbage in, garbage out
- Analogy: a manufacturing assembly line

**GasTown: Orchestrated Exploration of Incomplete Intent**
- Assumes intent is *incomplete* and will be discovered during execution
- Multi-agent with roles; agents make local decisions (Propulsion Principle)
- Optimized for: exploratory work, parallel discovery, handling surprises
- Failure mode: agents diverge or conflict → needs supervision (Witness/Deacon)
- Analogy: a construction crew with a foreman

**SpecKit: Spec-First with Constitutional Governance**
- Assumes intent can be *formally specified* before implementation
- Constitution constrains all downstream decisions; specs are executable
- The "inversion": code serves specs, not the other way around
- Optimized for: high-quality, auditable, regenerable implementations
- Failure mode: spec was wrong or incomplete → regenerate from updated spec
- Analogy: a legal system (constitution → laws → enforcement)

**HVE / HVE Core: Lifecycle-Structured Phase Execution**
- Assumes work follows a lifecycle (9 stages) with role-based participation
- RPI decomposes into Research → Plan → Implement → Review with context isolation
- Key constraint: "AI can't tell the difference between investigating and implementing"
- Optimized for: systematic progression through phases with appropriate expertise at each stage
- Failure mode: phase skipping or context contamination
- Analogy: a hospital (triage → diagnosis → treatment → follow-up)

**The IntentNet Explorer insight**: these are not competing approaches — they occupy different positions on the intent-completeness spectrum. The plan graph should capture which philosophy produced each node:
- SpecKit-mode: intent formally specified, constitutional compliance verified
- HVE-mode: intent structured into lifecycle phases with role-appropriate agents
- Attractor-mode: intent complete, deterministic production
- GasTown-mode: intent incomplete, multi-agent exploration with supervision

**Wasteland is orthogonal**: neither a philosophy of execution nor a lifecycle model. It's an economic/trust layer — a marketplace. It sits above all four as the reputation and federation substrate.

### 10.5 General Patterns and Workloads

Six patterns that recur across all systems:

1. **The Append-vs-Merge Tradeoff** — cxdb uses append-only turns with invalidation edges. Dolt (Beads, Wasteland) uses SQL-native branching with three-way merge. Git (SpecKit, GasTown) uses file-level merge. Each makes different conflicts easy: append-only has no write conflicts but can have semantic conflicts; branch-and-merge handles parallel work but needs merge resolution; git-based approaches inherit git's strengths and limitations.

2. **The Compaction Problem** — Leiden hierarchy (IntentNet Explorer) provides spatial compression. Semantic memory decay (Beads) provides temporal compression. Git history (SpecKit) is the implicit archive. No system has solved both spatial and temporal compaction in an integrated way.

3. **The Identity Spectrum** — From simplest to most federable: git attribution → hash-based IDs (Beads) → rig/role/name (GasTown) → StrongDM attestation → DoltHub handles (Wasteland) → Verifiable Credentials (W3C). Each step adds capability (attestation, role granularity, federation) at the cost of complexity.

4. **The Phase Boundary Problem** — Attractor uses natural-language edge conditions. RPI uses context isolation (`/clear` between phases). GasTown uses Molecules with typed I/O. SpecKit uses Phase -1 constitutional gates. All solve the same problem: how to make phase transitions explicit, observable, and enforceable. IntentNet Explorer visualizes these boundaries but doesn't create them.

5. **The Trust Bootstrapping Problem** — Wasteland's stamps require external attestation. SpecKit's constitutional gates require spec compliance. GasTown's Witness role supervises agent output. All need an initial trust assumption — who stamps the first stamp? Who writes the constitution? Who appoints the first Witness? The bootstrap is always human.

6. **The Digital Twin as Intent Projection** — A plan graph node that represents a future system state is a digital twin of intent. Federated subgraph subscription (Wasteland's MVR protocol) enables one team's intent projection to be visible to another team. The digital twin is not just a simulation — it's a navigable, queryable projection of what the system *should become*.

---

## References

1. [GitHub - stanford-oval/storm: An LLM-powered knowledge curation ...](https://github.com/stanford-oval/storm) - An LLM-powered knowledge curation system that researches a topic and generates a full-length report ...

2. [A GraphRAG Approach to Query-Focused Summarization - arXiv](https://arxiv.org/html/2404.16130v2) - GraphRAG generates community summaries by adding various element summaries (for nodes, edges, and re...

3. [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956) - We introduce Zep, a novel memory layer service for AI agents that outperforms the current state-of-t...

4. [getzep/graphiti: Build Real-Time Knowledge Graphs for AI Agents](https://github.com/getzep/graphiti) - Using Graphiti, we've demonstrated Zep is the State of the Art in Agent Memory. Read our paper: Zep:...

5. [Zep: Temporal Knowledge Graph Architecture - Emergent Mind](https://www.emergentmind.com/topics/zep-a-temporal-knowledge-graph-architecture) - Zep achieves state-of-the-art deep memory retrieval and complex temporal reasoning, as required by a...

6. [GraphRAG: Unlocking LLM discovery on narrative private data](https://www.microsoft.com/en-us/research/blog/graphrag-unlocking-llm-discovery-on-narrative-private-data/) - The referenced reports are pre-generated by the LLM for each semantic cluster in GraphRAG and, in tu...

7. [Concept Maps to Assess System Understanding: Are Graphical ...](https://pmc.ncbi.nlm.nih.gov/articles/PMC11428796/) - Our results indicate that concept mapping is better suited to assess functional system understanding...

8. [Concept Maps as an Effective Tool for Assessing Students' Systems ...](https://www.scirp.org/journal/paperinformation?paperid=27564) - This study examines the effectiveness of the concept map as a assessment tool for students' systems ...

9. [cxdb/docs/architecture.md at main - GitHub](https://github.com/strongdm/cxdb/blob/main/docs/architecture.md) - Small blobs (<128 bytes) are stored uncompressed. Type Registry. The registry stores type descriptor...

10. [strongdm/cxdb - GitHub](https://github.com/strongdm/cxdb) - CXDB is an AI Context Store for agents and LLMs, providing fast, branch-friendly storage for convers...

11. [C4 model: Home](https://c4model.com) - The C4 model for visualising software architecture. The C4 model is an easy to learn, developer frie...

12. [C4 Diagram: the New Way to Visualize Software Architecture](https://www.codesee.io/learning-center/c4-diagram) - The C4 diagram aims to offer a simplified view of the complex structure of a software system, making...

13. [arc42 - arc42](https://arc42.org) - arc42 provides a template for documentation and communication of software and system architectures. ...

14. [arc42 Documentation](https://arc42.org/documentation/) - arc42 offers a clear, simple and effective structure to document and communicate your software syste...

15. [spec-kit/spec-driven.md at main - GitHub](https://github.com/github/spec-kit/blob/main/spec-driven.md) - Version control systems adapted for specification-first workflows; Consistency checking through AI a...

16. [Diving Into Spec-Driven Development With GitHub Spec Kit](https://developer.microsoft.com/blog/spec-driven-development-spec-kit) - The backend engineer built it as a single on/off switch. The frontend developer assumed it would int...

17. [Hypervelocity Engineering: A Year on the Front Lines - LinkedIn](https://www.linkedin.com/pulse/hypervelocity-engineering-year-front-lines-mike-lanzetta-45mtc) - A year ago, I began documenting a framework our team called Hypervelocity Engineering (HVE) - a deli...

18. [What is Hypervelocity Engineering? - LinkedIn](https://www.linkedin.com/pulse/what-hypervelocity-engineering-mike-lanzetta-ckfwc) - It means building AI guidance and adapting it over time, resulting in both increased velocity and lo...

19. [Arena3Dweb: interactive 3D visualization of multilayered networks](https://pmc.ncbi.nlm.nih.gov/articles/PMC8128064/) - The first, fully interactive and dependency-free, web application which allows the visualization of ...

20. [TOGAF Vs. Zachman: Which Enterprise Architecture Framework ...](https://cioindex.com/reference/togaf-vs-zachman/) - While Zachman is centered on identifying diverse viewpoints, TOGAF, on the other hand, is centered o...

21. [TOGAF vs Zachman: What's The Difference? – BMC Software | Blogs](https://www.bmc.com/blogs/togaf-vs-zachman/) - Zachman and TOGAF are two of the most popular frameworks that help you implement Enterprise Architec...

22. [Architecture decision record (ADR) examples for software planning ...](https://github.com/joelparkerhenderson/architecture-decision-record) - An architecture decision record (ADR) is a document that captures an important architecture decision...

23. [ADR process - AWS Prescriptive Guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html) - An architectural decision record (ADR) is a document that describes a choice the team makes about a ...

24. [Recovering Trace Links Between Software Documentation And Code](https://dl.acm.org/doi/10.1145/3597503.3639130) - This paper presents our approach TransArC for TLR between architecture documentation and code, using...

25. [HVE Core — Microsoft](https://microsoft.github.io/hve-core/) - Open-source Human-AI Engineering framework. 9-stage AI-assisted project lifecycle with RPI (Research → Plan → Implement → Review) workflow. Phase-based agent execution with context isolation and typed artifact handoff.

26. [steveyegge/beads — GitHub](https://github.com/steveyegge/beads) - Dependency-aware task management system with Dolt-backed versioned storage, semantic memory decay, and atomic claim operations for agent coordination.

27. [GasTown Documentation — docs.gastownhall.ai](https://docs.gastownhall.ai) - Multi-agent coordination framework with full role taxonomy (Mayor, Deacon, Witness, Crew, Polecats), Molecules/Formulas workflow system, and Propulsion Principle for local agent decision-making.

28. [Wasteland SKILL.md — gastownhall/marketplace GitHub](https://github.com/gastownhall/marketplace) - Marketplace dynamics for agent work with multi-dimensional stamp-based reputation, portable DoltHub identity, Wanted board with fractal decomposition, and MVR protocol for cross-instance trust.

