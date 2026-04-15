# Tool Schemas

Formal JSON schemas for all 4 R.A.I.N. Lab MCP tools. These schemas define the exact input parameters and output structures.

## james_query_episodic_memory

### Input Schema

```json
{
  "type": "object",
  "properties": {
    "query": {
      "type": "string",
      "description": "Search term — an entity name, topic, or keyword to look up in episodic memory",
      "minLength": 1,
      "maxLength": 2000
    },
    "entity_type": {
      "type": ["string", "null"],
      "description": "Filter entities by type",
      "enum": ["concept", "method", "finding", "agent", "experiment", null]
    },
    "include_governed": {
      "type": "boolean",
      "description": "If true, also returns governed memory candidates from the review queue",
      "default": false
    },
    "artifact_path": {
      "type": ["string", "null"],
      "description": "Path to a specific session artifact JSON. Default: scans meeting_archives/session_artifacts/",
      "default": null
    }
  },
  "required": ["query"]
}
```

### Output Schema

```json
{
  "type": "object",
  "properties": {
    "entity": {
      "type": ["string", "null"],
      "description": "Matched entity description, or null if not found"
    },
    "insights": {
      "type": "array",
      "items": { "type": "string" },
      "description": "Recorded insights for the matching topic"
    },
    "connections": {
      "type": "array",
      "items": { "type": "string" },
      "description": "Entity relationship strings in format 'A --[rel]--> B'"
    },
    "governed_candidates": {
      "type": "array",
      "description": "Only present when include_governed=true",
      "items": {
        "type": "object",
        "properties": {
          "id": { "type": "string", "description": "SHA-256 fingerprint (16 chars)" },
          "status": { "type": "string", "enum": ["pending_review", "needs_evidence"] },
          "session_id": { "type": "string" },
          "topic": { "type": "string" },
          "agent": { "type": "string" },
          "candidate_memory": { "type": "string" },
          "source_type": { "type": "string", "enum": ["paper", "user", "inference"] },
          "confidence": { "type": "number", "minimum": 0, "maximum": 1 },
          "provenance": { "type": "array", "items": { "type": "string" } },
          "priority_score": { "type": "integer" },
          "review_by": { "type": "string", "format": "date-time" },
          "expires_at": { "type": "string", "format": "date-time" }
        }
      }
    },
    "research_graph": {
      "type": "string",
      "description": "ASCII representation of entity connections"
    }
  }
}
```

---

## james_generate_hypothesis_tree

### Input Schema

```json
{
  "type": "object",
  "properties": {
    "root_hypothesis": {
      "type": "string",
      "description": "The primary hypothesis to test",
      "minLength": 1
    },
    "sub_hypotheses": {
      "type": ["array", "null"],
      "items": { "type": "string" },
      "description": "Child hypotheses branching from the root"
    },
    "exploration_weight": {
      "type": "number",
      "description": "UCB1 exploration constant. Higher = more exploration, lower = more exploitation",
      "default": 1.41,
      "minimum": 0
    }
  },
  "required": ["root_hypothesis"]
}
```

### Output Schema

```json
{
  "type": "object",
  "properties": {
    "tree": {
      "type": "object",
      "description": "Serialized hypothesis tree",
      "properties": {
        "nodes": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "node_id": { "type": "integer" },
              "hypothesis": { "type": "string" },
              "parent_id": { "type": ["integer", "null"] },
              "status": { "type": "string", "enum": ["active", "proven", "disproven"] },
              "visits": { "type": "integer" },
              "total_score": { "type": "number" },
              "children_ids": { "type": "array", "items": { "type": "integer" } },
              "evidence": { "type": "array", "items": { "type": "string" } },
              "disproof_reason": { "type": "string" }
            }
          }
        },
        "next_id": { "type": "integer" }
      }
    },
    "exploration_summary": {
      "type": "string",
      "description": "Human-readable tree state summary"
    },
    "selected_node_id": {
      "type": "integer",
      "description": "UCB1-selected node to explore next"
    },
    "selected_hypothesis": {
      "type": "string",
      "description": "Hypothesis text of the selected node"
    },
    "selected_prompt": {
      "type": "string",
      "description": "Meeting-injection prompt framing discussion around the selected node"
    }
  }
}
```

---

## james_verify_truth_layer

### Input Schema

```json
{
  "type": "object",
  "properties": {
    "claim": {
      "type": "string",
      "description": "The claim or conclusion to verify",
      "minLength": 1
    },
    "evidence_sources": {
      "type": "array",
      "items": { "type": "string" },
      "description": "Paper filenames or URLs that support the claim",
      "minItems": 0
    },
    "evidence_quotes": {
      "type": "array",
      "items": { "type": "string" },
      "description": "Direct quotes from sources (verified against corpus)",
      "minItems": 0
    },
    "confidence": {
      "type": "number",
      "description": "Confidence in the claim (0.0 to 1.0)",
      "minimum": 0,
      "maximum": 1
    },
    "repro_steps": {
      "type": ["array", "null"],
      "items": { "type": "string" },
      "description": "Steps to reproduce or verify the claim",
      "default": []
    },
    "run_circuit_breaker": {
      "type": "boolean",
      "description": "If true, also runs the SAT-solver circuit breaker on the claim",
      "default": false
    }
  },
  "required": ["claim", "evidence_sources", "evidence_quotes", "confidence"]
}
```

### Output Schema

```json
{
  "type": "object",
  "properties": {
    "grounded_response": {
      "type": "object",
      "properties": {
        "answer": { "type": "string" },
        "confidence": { "type": "number" },
        "provenance": { "type": "array", "items": { "type": "string" } },
        "evidence": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "source": { "type": "string" },
              "quote": { "type": "string" },
              "span_start": { "type": ["integer", "null"] },
              "span_end": { "type": ["integer", "null"] }
            }
          }
        },
        "repro_steps": { "type": "array", "items": { "type": "string" } },
        "grounded": { "type": "boolean" },
        "red_badge": { "type": "boolean" }
      }
    },
    "circuit_breaker": {
      "type": ["object", "null"],
      "description": "Only present when run_circuit_breaker=true",
      "properties": {
        "triggered": { "type": "boolean" },
        "formula_readable": { "type": "string" },
        "satisfiable": { "type": "boolean" },
        "override_message": { "type": "string" }
      }
    },
    "citation_verification": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "quote": { "type": "string" },
          "verified": { "type": "boolean" },
          "source": { "type": ["string", "null"] },
          "match": { "type": "string", "enum": ["exact", "fuzzy"] }
        }
      }
    }
  }
}
```

---

## james_execute_hardware_routine

### Input Schema

```json
{
  "type": "object",
  "properties": {
    "command": {
      "type": "string",
      "description": "Hardware command to execute",
      "enum": ["status", "discover", "gpio_read", "gpio_write"]
    },
    "pin": {
      "type": ["integer", "null"],
      "description": "GPIO pin number. Required for gpio_read and gpio_write.",
      "minimum": 0,
      "maximum": 53
    },
    "value": {
      "type": ["integer", "null"],
      "description": "Pin value (0 or 1). Required for gpio_write.",
      "enum": [0, 1, null]
    },
    "device_alias": {
      "type": ["string", "null"],
      "description": "Target device alias (e.g., 'pico0', 'arduino0'). Default: first discovered device.",
      "default": null
    }
  },
  "required": ["command"]
}
```

### Output Schema

```json
{
  "type": "object",
  "properties": {
    "success": { "type": "boolean" },
    "command": { "type": "string" },
    "result": {
      "description": "Command-specific result. String for gpio commands, object for status/discover."
    },
    "device": {
      "type": ["object", "null"],
      "properties": {
        "alias": { "type": "string" },
        "board": { "type": "string" },
        "transport": { "type": "string" }
      }
    },
    "error": {
      "type": ["string", "null"],
      "description": "Error message if success is false"
    }
  }
}
```
