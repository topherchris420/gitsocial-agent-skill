# R.A.I.N. Lab Research Protocol

The Recursive Autonomous Intelligence Network (R.A.I.N.) Lab enforces a 5-stage research protocol that ensures every conclusion is evidence-grounded, formally verified, and reproducible.

## The 5 Stages

### Stage 1: Corpus Ingestion

Before any research session begins, the system ingests the local research library — all `.md` and `.txt` files in the library path. Papers are indexed by filename and content keywords for fast retrieval.

**Relevant tools:** `james_query_episodic_memory` (for retrieving prior context), the built-in `search_library` and `read_paper` MCP tools.

### Stage 2: Hypothesis Generation

Research questions are decomposed into a branching hypothesis tree using UCB1-based exploration (multi-armed bandit). Each node represents a distinct hypothesis that can be:

- **Active** — Currently under investigation
- **Proven** — Accepted by the discovery gate (sufficient evidence + peer critique)
- **Disproven** — Pruned by the circuit breaker or peer critique (recursive — disproven nodes prune their children)

The UCB1 selection balances exploitation (high-scoring hypotheses) with exploration (under-visited hypotheses):

```
UCB1(node) = mean_score/10 + C × √(ln(total_visits) / node_visits)
```

Where `C` is the exploration weight (default √2 ≈ 1.41).

**Relevant tools:** `james_generate_hypothesis_tree`

### Stage 3: Evidence Collection & Grounding

For each hypothesis under test, agents must:

1. Search the local corpus for supporting/contradicting evidence
2. Extract direct quotes with source attribution
3. Assign an honest confidence score (0.0–1.0)
4. Document reproduction steps

The truth layer builds a **grounded response envelope** that wraps every claim with:
- `provenance` — Which papers support the claim
- `evidence` — Direct quotes with character-level spans
- `confidence` — Bounded to [0.0, 1.0]
- `grounded` — Boolean: does the claim have both provenance AND evidence?
- `red_badge` — Inverse of grounded; if true, the claim is untrusted

**Relevant tools:** `james_verify_truth_layer`

### Stage 4: Circuit Breaker Intervention

When the StagnationMonitor detects agents looping on a contested hypothesis, the circuit breaker intervenes:

1. **Parse** — Extracts propositional structure from the hypothesis using regex-based NLP
2. **Formalize** — Converts to CNF (Conjunctive Normal Form) boolean formula
3. **Prove** — Invokes the `logic_prover` WASM plugin (DPLL SAT solver) via the Rust daemon
4. **Verdict** — Injects a `SYSTEM_OVERRIDE` message into the meeting:
   - **UNSATISFIABLE** → "The argument is formally FALSE. Pivot to alternative hypotheses."
   - **SATISFIABLE** → "The argument is internally consistent but stagnated. Introduce new evidence."

The circuit breaker is deterministic — it does not depend on LLM output. This prevents infinite debate loops.

**Relevant tools:** `james_verify_truth_layer` (with `run_circuit_breaker=true`)

### Stage 5: Memory Governance

After a research session, all conclusions enter the **governed memory review queue**:

- Each candidate memory gets a **fingerprint** (SHA-256 of session_id + turn_index + content)
- **Priority scoring** ranks candidates by: review status (+20 for pending_review), confidence (+0–20), and replay failures (+10–40)
- **ACL policies** control who can read/write each memory
- **Expiration** — Low-confidence memories expire after 30 days; high-confidence after 90 days
- **Replay failures** from session replays boost priority (grounded_turn_ratio failures get +40)

The queue is persisted at `state/memory_review_queue.json` and processed by the memory governance daemon.

**Relevant tools:** `james_query_episodic_memory` (with `include_governed=true`)

## Memory Source Types

| Source Type | Description | Trust Level |
|-------------|-------------|-------------|
| `paper` | Grounded in a corpus paper with provenance | Highest |
| `user` | Direct user input or observation | High |
| `inference` | Agent-generated conclusion without direct citation | Requires review |

## Low-Signal Filtering

The following patterns are automatically filtered from memory candidates:
- "meeting adjourned"
- "great discussion everyone"
- "is processing... let me gather my thoughts"
- "[search:" (tool invocation artifacts)

These are noise patterns that do not contain research value.
