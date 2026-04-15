# Agentic Workflows

Multi-tool orchestration patterns for using the R.A.I.N. Lab ecosystem tools together. These patterns are designed for autonomous agent operation with appropriate human-in-the-loop checkpoints.

## Workflow 1: Literature Review Pipeline

**Goal:** Systematically review a research topic using the lab's corpus and memory.

```
Step 1: james_query_episodic_memory
       query="<topic>", include_governed=true
       → Retrieve all prior research context and pending review items

Step 2: (built-in) search_library
       query="<topic>"
       → Find relevant papers in the corpus

Step 3: (built-in) read_paper
       filename="<best_match>.md"
       → Read the full paper content

Step 4: james_verify_truth_layer
       claim="<summary of findings>"
       evidence_sources=["<paper>.md"]
       evidence_quotes=["<direct quote>"]
       confidence=<score>
       → Verify the summary is grounded in real evidence

Step 5: Present results to user with grounding status
```

## Workflow 2: Hypothesis Exploration

**Goal:** Rigorously test competing explanations for an observed phenomenon.

```
Step 1: james_query_episodic_memory
       query="<phenomenon>"
       → Check what's already known

Step 2: james_generate_hypothesis_tree
       root_hypothesis="<main explanation>"
       sub_hypotheses=["<alt1>", "<alt2>", "<alt3>"]
       → Generate branching research directions

Step 3: For the UCB1-selected hypothesis:
       a) Gather evidence from corpus (search_library + read_paper)
       b) james_verify_truth_layer with run_circuit_breaker=true
          → Formally verify the hypothesis

Step 4: If grounded → Report as confirmed finding
       If red_badge → Pivot to next hypothesis (re-run Step 3)
       If circuit_breaker fires → Follow override message guidance
```

## Workflow 3: Hardware-Assisted Experiment

**Goal:** Validate a digital hypothesis with physical observation.

```
Step 1: james_execute_hardware_routine
       command="discover"
       → Confirm available devices

Step 2: james_execute_hardware_routine
       command="status"
       → Check device readiness

Step 3: james_generate_hypothesis_tree
       root_hypothesis="<physical prediction>"
       → Define what we expect to observe

Step 4: ⚠️ HUMAN CHECKPOINT — Confirm with user before actuating hardware

Step 5: james_execute_hardware_routine
       command="gpio_write", pin=<n>, value=1
       → Execute the physical test

Step 6: james_execute_hardware_routine
       command="gpio_read", pin=<sensor_pin>
       → Read sensor result

Step 7: james_verify_truth_layer
       claim="<observed result matches prediction>"
       evidence_sources=["hardware_observation"]
       evidence_quotes=["GPIO pin <n> read value: <v>"]
       confidence=<based on observation>
       → Ground the experimental conclusion
```

## Workflow 4: Memory Governance Audit

**Goal:** Review and prioritize pending memory candidates for quality assurance.

```
Step 1: james_query_episodic_memory
       query="*", include_governed=true
       → Pull all governed memory candidates

Step 2: Sort by priority_score (already done by the memory governance system)

Step 3: For each "needs_evidence" candidate:
       a) search_library for supporting papers
       b) james_verify_truth_layer to check groundedness
       c) If grounded → Upgrade to "pending_review"
       d) If ungrounded → Flag for removal

Step 4: Report audit results to user:
       - N candidates reviewed
       - N upgraded to pending_review
       - N flagged as ungrounded
```

## Workflow 5: Cross-Agent Research Handoff

**Goal:** Allow an external agent to pick up where a R.A.I.N. Lab session left off.

```
Step 1: james_query_episodic_memory
       query="<research topic>", include_governed=true
       → Get full context from the previous session

Step 2: Read governed candidates to understand:
       - What was proven (confidence > 0.85)
       - What still needs evidence
       - What was disproven

Step 3: james_generate_hypothesis_tree
       root_hypothesis="<continue from last session's best lead>"
       sub_hypotheses=["<unexplored directions>"]
       → Continue the research tree

Step 4: Proceed with evidence collection and verification
       (Workflow 2, Step 3 onwards)
```

## Agent-to-Agent Communication Pattern

When multiple agents share the same MCP server, they communicate through the governed memory system:

1. **Agent A** records an insight via `james_query_episodic_memory` 
2. The insight enters the governed memory review queue
3. **Agent B** queries the same topic and discovers Agent A's pending insight
4. **Agent B** verifies the insight through `james_verify_truth_layer`
5. If grounded, the insight is promoted; if not, it's flagged

This creates a natural peer-review loop where agents verify each other's work without direct communication.

## Safety Rules for Autonomous Operation

1. **NEVER** run `gpio_write` without explicit user approval
2. **ALWAYS** verify claims before storing them in memory
3. **RESPECT** confidence thresholds — findings below 0.5 confidence must be labeled as speculative
4. **HONOR** circuit breaker verdicts — if the SAT solver says UNSAT, pivot immediately
5. **LOG** all tool invocations for audit trail reproducibility
