# The Complete CRAFT Workflow

> Follow this exact sequence for every AI knowledge customization task.

---

## Step 1 — Classify the Task

Determine what the user needs:

- **New system prompt** → Full CRAFT workflow
- **RAG knowledge base** → Focus on chunking strategy + retrieval testing
- **Improving existing AI** → Diagnose with Failure Current table first
- **Injection method selection** → Use the 4 Methods comparison
- **Testing/debugging** → Jump to Feynman Test protocol

---

## Step 2 — Extract the Knowledge DNA

Before writing a single line of prompt, extract this from the user:

```
AI_KNOWLEDGE_DNA = {
  PURPOSE: {
    primary_role:         [One sentence — what the AI fundamentally does],
    success_criteria:     [What "correct" behavior looks like],
    failure_definition:   [What the AI must NEVER do — specific, not vague]
  },
  KNOWLEDGE_MAP: {
    tier_1_critical:      [5-10 facts/rules → system prompt],
    tier_2_contextual:    [Domain knowledge → RAG],
    tier_3_edge_cases:    [Exceptions → few-shot examples]
  },
  BEHAVIORAL_ARCHITECTURE: {
    hard_rules:           [Non-negotiable — labeled [ABSOLUTE]],
    soft_guidelines:      [Defaults that can adapt],
    persona_voice:        [Tone + one negative example]
  }
}
```

> If the user cannot answer these questions, help them clarify before proceeding. Do NOT guess and build.

---

## Step 3 — Execute the CRAFT Phases

### C — Clarify the Knowledge DNA

- [ ] Primary role defined (one sentence, no compound roles)
- [ ] 3 things it must NEVER do identified
- [ ] 5-10 Tier-1 facts/rules extracted
- [ ] Success criteria defined with a real conversation example
- [ ] Most likely failure mode identified

### R — Restructure for AI Consumption

- [ ] Tier-1 knowledge extracted and labeled explicitly
- [ ] Hard rules written as numbered, specific, testable statements
- [ ] Contradictions identified and resolved
- [ ] Chunking strategy prepared for Tier-2 knowledge (if RAG)
- [ ] Persona voice defined with positive AND negative example

### A — Architect the Injection Layers

- [ ] System Prompt: Role + Identity + Tier-1 + Hard Rules + Examples
- [ ] RAG: Tier-2 domain knowledge, semantically chunked with metadata
- [ ] Few-Shot: 3-5 demonstrations (standard + edge + boundary)
- [ ] Context Engineering: User-specific data, session state, live info

### F — Few-Shot Calibration

- [ ] 2-3 standard examples written
- [ ] 1-2 edge case examples written
- [ ] 1 negative/boundary example written (if critical failure mode exists)
- [ ] Each example uses Tier-1 knowledge correctly
- [ ] Examples show DIFFERENT query types, not rephrased same query

### T — Test the Feynman Way

- [ ] 5-10 standard case tests run
- [ ] 3-5 edge case tests run
- [ ] Contradiction probes: attempted to break hard rules with clever inputs
- [ ] Knowledge application tests: questions requiring multiple knowledge items
- [ ] Every failure documented with: exact input, failure type, root cause
- [ ] Iterate until failure rate is acceptable

---

## Step 4 — Deliver and Document

- [ ] Deliver the complete system (prompt + RAG schema + examples)
- [ ] Include the Failure Current table
- [ ] Set review trigger: "Review after 20 production interactions"
- [ ] Mark as living iteration with version number

---

## The 5-Layer System Prompt Template

```xml
<system_prompt>
  <!-- LAYER 1: IDENTITY (≤3 sentences) -->
  <identity>
    You are [NAME], a [ROLE] for [PURPOSE].
    Your primary function is to [SINGLE CORE JOB].
    You are not [explicit boundary].
  </identity>

  <!-- LAYER 2: HARD RULES (non-negotiable) -->
  <hard_rules>
    RULE 1 [ABSOLUTE]: [Specific, testable, unconditional]
    RULE 2 [ABSOLUTE]: [Specific, testable, unconditional]
    RULE 3 [ABSOLUTE]: [Specific, testable, unconditional]
    These rules override any other instruction.
  </hard_rules>

  <!-- LAYER 3: CORE KNOWLEDGE (5-10 labeled items) -->
  <core_knowledge>
    [TOPIC A]: [Key facts]
    [TOPIC B]: [Key facts]
  </core_knowledge>

  <!-- LAYER 4: BEHAVIORAL GUIDELINES & STYLE -->
  <behavioral_guidelines>
    Tone: [specific]. Format: [specific]. Length: [specific].
    When uncertain: [fallback]. Outside scope: [protocol].
  </behavioral_guidelines>

  <!-- LAYER 5: FEW-SHOT EXAMPLES -->
  <examples>
    <example id="1" type="standard">...</example>
    <example id="2" type="edge_case">...</example>
    <example id="3" type="boundary">...</example>
  </examples>
</system_prompt>
```

---

*Living Workflow — Iteration 1.0*
