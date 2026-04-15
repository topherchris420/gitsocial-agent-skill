---
name: james-ecosystem
description: >
  Access the R.A.I.N. Lab multi-agent research OS via MCP. Use when the user
  needs to query governed episodic memory, generate branching hypothesis trees,
  verify claims against a grounding truth layer with circuit-breaker logic, or
  execute hardware routines on connected peripherals (Arduino, Pico, STM32,
  Aardvark, Raspberry Pi). Provides 4 MCP tools for conducting rigorous,
  evidence-grounded research across both digital and physical domains.
license: MPL-2.0
compatibility: >
  Requires Python 3.10+, the fastmcp library, and the james_library package.
  The R.A.I.N. Lab MCP server must be running (python mcp_server.py).
  Hardware tools require --enable-hardware-routines flag and connected devices.
metadata:
  author: topherchris420
  version: "1.0.0"
  repository: https://github.com/topherchris420/james_library
---

Access the R.A.I.N. Lab intelligence ecosystem via 4 MCP tools. Every tool returns structured JSON. Use these tools together to conduct research that meets R.A.I.N. Lab standards: evidence-grounded, formally verified, and reproducible.

## CRITICAL: Grounding-First Research Protocol

**STOP. Read this before calling any tool.**

The R.A.I.N. Lab enforces a strict grounding-first research protocol. Every claim, hypothesis, or result you produce using these tools MUST be:

1. **Evidence-backed** — Cite specific sources and quotes from the research corpus
2. **Confidence-scored** — Assign an honest confidence value (0.0–1.0)
3. **Reproducible** — Include reproduction steps so others can verify
4. **Provenance-tracked** — Record which papers/sources support each claim

**NEVER** fabricate citations, inflate confidence scores, or bypass the truth layer. If a claim cannot be grounded, say so explicitly — the circuit breaker will catch it anyway.

## Prerequisites

1. **Check MCP server**: The R.A.I.N. Lab MCP server must be running. If tools return connection errors, the user needs to start it with `python mcp_server.py`.
2. **Library path**: The server needs access to the research library. Set via `--library-path` or `JAMES_LIBRARY_PATH` environment variable.
3. **Hardware (optional)**: For `james_execute_hardware_routine`, the server must be started with `--enable-hardware-routines` and the Rust daemon should be running at `--daemon-url` (default: `http://127.0.0.1:4200`).

## Tool Reference

### 1. `james_query_episodic_memory`

Query the R.A.I.N. Lab's governed episodic memory system. Retrieves research entities, topic insights, entity connections, and optionally governed memory candidates from the review queue.

**When to use:** When you need historical research context, want to recall what the lab has previously investigated, or need to check if a topic has been studied before.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | `string` | Yes | Search term — an entity name, topic, or keyword |
| `entity_type` | `string \| null` | No | Filter entities by type: `"concept"`, `"method"`, `"finding"`, etc. |
| `include_governed` | `bool` | No | If `true`, also returns governed memory candidates from the review queue (pending_review, needs_evidence items). Default: `false` |
| `artifact_path` | `string \| null` | No | Path to a specific session artifact JSON to scan for governed candidates. Default: scans `meeting_archives/session_artifacts/` |

**Returns:**
```json
{
  "entity": "cymatics | null — matched entity with description and type",
  "insights": ["list of recorded insights for the matching topic"],
  "connections": ["entity1 --[relationship]--> entity2"],
  "governed_candidates": [
    {
      "id": "sha256-fingerprint",
      "status": "pending_review | needs_evidence",
      "candidate_memory": "the actual memory content",
      "confidence": 0.85,
      "priority_score": 70,
      "provenance": ["source1.md", "source2.md"]
    }
  ],
  "research_graph": "ASCII representation of entity connections"
}
```

**Example usage:**
```
Query episodic memory for "resonance frequency" to see what the lab has studied.
Then check governed candidates to find claims that still need evidence.
```

---

### 2. `james_generate_hypothesis_tree`

Generate a branching hypothesis tree using UCB1-based exploration. Creates a root hypothesis with optional sub-hypotheses, then uses multi-armed bandit selection to identify the most promising research direction.

**When to use:** When you need to explore multiple competing explanations for a phenomenon, or when a research question has several possible answers that need rigorous testing.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `root_hypothesis` | `string` | Yes | The primary hypothesis to test (e.g., "Acoustic resonance at 432 Hz amplifies on circular steel plates") |
| `sub_hypotheses` | `list[string] \| null` | No | Child hypotheses branching from the root. Each will be added as a child node. |
| `exploration_weight` | `float` | No | UCB1 exploration constant. Higher values favor exploring under-visited nodes. Default: `1.41` (√2) |

**Returns:**
```json
{
  "tree": {
    "nodes": [
      {
        "node_id": 0,
        "hypothesis": "Acoustic resonance at 432 Hz...",
        "parent_id": null,
        "status": "active",
        "visits": 0,
        "total_score": 0.0,
        "children_ids": [1, 2],
        "evidence": [],
        "disproof_reason": ""
      }
    ],
    "next_id": 3
  },
  "exploration_summary": "HYPOTHESIS TREE STATE:\n==============...",
  "selected_node_id": 1,
  "selected_hypothesis": "Resonance amplified by circular geometry",
  "selected_prompt": "### CURRENT HYPOTHESIS UNDER TEST\n..."
}
```

**Example usage:**
```
Generate a hypothesis tree with root "Chladni patterns are frequency-dependent"
and sub-hypotheses ["Higher frequencies produce more complex patterns",
"Plate material affects pattern symmetry", "Amplitude threshold exists for pattern formation"].
```

---

### 3. `james_verify_truth_layer`

Validate a claim against the R.A.I.N. Lab truth layer. Builds a grounded response envelope with explicit provenance, evidence, and confidence scoring. Optionally triggers the circuit breaker (SAT solver) to formally evaluate the logical consistency of the argument.

**When to use:** After generating any research claim or conclusion. This is the quality gate — use it BEFORE presenting results to the user.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `claim` | `string` | Yes | The claim or conclusion to verify |
| `evidence_sources` | `list[string]` | Yes | Paper filenames or URLs that support the claim |
| `evidence_quotes` | `list[string]` | Yes | Direct quotes from sources (must exist in the corpus) |
| `confidence` | `float` | Yes | Your honest confidence in the claim (0.0–1.0) |
| `repro_steps` | `list[string] \| null` | No | Steps to reproduce or verify the claim. Default: `[]` |
| `run_circuit_breaker` | `bool` | No | If `true`, also runs the formal logic circuit breaker on the claim. Default: `false` |

**Returns:**
```json
{
  "grounded_response": {
    "answer": "the original claim",
    "confidence": 0.85,
    "provenance": ["source1.md"],
    "evidence": [
      {"source": "cymatics_overview.md", "quote": "...", "span_start": 42, "span_end": 128}
    ],
    "repro_steps": ["Step 1: ..."],
    "grounded": true,
    "red_badge": false
  },
  "circuit_breaker": {
    "triggered": true,
    "formula_readable": "P1 AND (NOT P2 OR P3)",
    "satisfiable": true,
    "override_message": "The logical formula is satisfiable..."
  },
  "citation_verification": [
    {"quote": "...", "verified": true, "source": "cymatics_overview.md", "match": "exact"}
  ]
}
```

**CRITICAL:** If `grounded_response.red_badge` is `true`, the claim is **UNGROUNDED** — do NOT present it as fact. Either find supporting evidence or discard the claim.

---

### 4. `james_execute_hardware_routine`

Execute hardware routines on connected peripherals via the R.A.I.N. Rust daemon or firmware bridge. Supports GPIO read/write, device discovery, and status queries.

**When to use:** When the user wants to interact with physical hardware (Arduino, Pico, STM32, Aardvark I2C/SPI, Raspberry Pi GPIO) as part of a research experiment.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `command` | `string` | Yes | One of: `"status"`, `"discover"`, `"gpio_read"`, `"gpio_write"` |
| `pin` | `int \| null` | No | GPIO pin number (required for `gpio_read` and `gpio_write`) |
| `value` | `int \| null` | No | Pin value 0 or 1 (required for `gpio_write`) |
| `device_alias` | `string \| null` | No | Target device alias (e.g., `"pico0"`, `"arduino0"`). Default: first discovered device |

**Returns:**
```json
{
  "success": true,
  "command": "gpio_write",
  "result": "ok",
  "device": {
    "alias": "pico0",
    "board": "rp2040",
    "transport": "serial"
  }
}
```

> **⚠️ PHYSICAL WORLD EFFECTS:** `gpio_write` actuates real hardware. ALWAYS confirm with the user before writing to GPIO pins. Never run `gpio_write` autonomously without explicit user approval.

**Error cases:**
- `"Hardware routines are disabled"` → Server needs `--enable-hardware-routines` flag
- `"Rust daemon unavailable"` → Start the R.A.I.N. daemon or connect hardware directly
- `"No devices discovered"` → Check USB connections and serial ports

---

## Composing Tools: The R.A.I.N. Research Pipeline

The 4 tools are designed to be used in sequence for rigorous research:

```
1. james_query_episodic_memory    → "What do we already know?"
2. james_generate_hypothesis_tree → "What should we test next?"
3. james_verify_truth_layer       → "Is our conclusion grounded?"
4. james_execute_hardware_routine → "Can we observe it physically?"
```

**Example multi-tool flow:**

1. Query episodic memory for "cymatics" to retrieve prior research context
2. Generate a hypothesis tree with competing explanations for observed patterns
3. For the UCB1-selected hypothesis, gather evidence from the corpus
4. Verify the conclusion through the truth layer (with circuit breaker enabled)
5. If grounded AND hardware is available, execute a GPIO routine to physically test

**For reports and summaries**, always run the truth layer on every conclusion before presenting to the user. If the circuit breaker fires, pivot to the alternative hypothesis suggested in the override message.

## Error Handling

- **"MCP server not running"** → User needs to start `python mcp_server.py`
- **"Module not available"** → The james_library package is not installed or not on PYTHONPATH
- **"Policy block"** → Query contained a blocked meta-instruction phrase
- **"No match found in local corpus"** → The evidence quote doesn't exist in the library; find a real citation
- **"Circuit breaker skipped"** → Could not parse the claim into a logical formula; simplify the argument

## Tips

- Use `include_governed=true` in memory queries to find claims that still need peer review
- Set `exploration_weight` higher (e.g., 2.0) when you want to explore broadly, lower (e.g., 0.5) when you want to exploit known-good hypotheses
- Always verify citations with the truth layer — the `citation_verification` array tells you if each quote actually exists in the corpus
- For hardware experiments, always run `status` or `discover` first to confirm device connectivity
- For the full R.A.I.N. research protocol, read `references/research-protocol.md`
- For JSON schemas of all tool I/O, read `references/tool-schemas.md`
- For multi-agent orchestration patterns, read `references/agentic-workflows.md`
