---
name: customizing-ai-knowledge
description: >
  Architects custom knowledge for AI models using the CRAFT framework
  (Clarify, Restructure, Architect, Few-Shot, Test). Use when the user
  wants to create a system prompt, build a RAG knowledge base, customize
  an AI assistant, inject domain knowledge into an AI, write few-shot
  examples, or design an AI knowledge architecture. Triggers on keywords:
  system prompt, RAG, knowledge base, customize AI, prompt engineering,
  few-shot, fine-tune, AI assistant setup, knowledge injection, CRAFT.
---

# AI Knowledge Customization System

> **The Iron Law:** The AI's quality ceiling is set by your knowledge architecture, not the AI's capacity. The most powerful AI in the world, given poorly structured knowledge, will perform like a poorly informed assistant.

## When to use this skill

- User wants to create or improve a system prompt for an AI assistant
- User is building a RAG knowledge base or vector store for AI retrieval
- User wants to customize an AI with domain-specific knowledge
- User asks about prompt engineering, few-shot examples, or knowledge injection
- User wants to set up an AI assistant for a specific role or task
- User is evaluating whether to use system prompts, RAG, fine-tuning, or context engineering
- User needs to debug why an AI is ignoring, misapplying, or hallucinating around custom knowledge

## Quick Reference — The 4 Injection Methods

Use this table first to determine WHERE the user's knowledge belongs.

| Method | Best For | Token Budget | Update Frequency |
|---|---|---|---|
| **System Prompt** | Identity, hard rules, Tier-1 knowledge (5-10 items) | ≤ ~2,000 tokens structured | Rarely — core behavior |
| **RAG** | Large domain knowledge, frequently updated facts | Unlimited (retrieved at query time) | As needed — dynamic |
| **Few-Shot Examples** | Teaching HOW to apply knowledge (2-5 demos) | 500-1,500 tokens | When behavior needs correction |
| **Context Engineering** | User-specific data, session state, live information | Per-session | Every session |

> **The Architect's Compass:** *"If I give this AI a real user query it has never seen before — will it find the right knowledge, apply it correctly, and stay in role? How do I know for certain?"*

## Workflow

Follow this exact sequence for every AI knowledge customization task:

### Step 1 — CLASSIFY THE TASK

Determine what the user needs:

- [ ] **New system prompt** → Full CRAFT workflow
- [ ] **RAG knowledge base** → Focus on chunking strategy + retrieval testing
- [ ] **Improving existing AI** → Diagnose with Failure Current table first
- [ ] **Injection method selection** → Use the 4 Methods comparison
- [ ] **Testing/debugging** → Jump to Feynman Test protocol

### Step 2 — FILL THE KNOWLEDGE DNA

Before writing a single line of prompt, extract these from the user:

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

### Step 3 — EXECUTE THE CRAFT FRAMEWORK

Run through each phase sequentially:

**C — Clarify the Knowledge DNA**
- [ ] Primary role defined (one sentence, no compound roles)
- [ ] 3 things it must NEVER do identified
- [ ] 5-10 Tier-1 facts/rules extracted
- [ ] Success criteria defined with a real conversation example
- [ ] Most likely failure mode identified

**R — Restructure for AI Consumption**
- [ ] Tier-1 knowledge extracted and labeled explicitly
- [ ] Hard rules written as numbered, specific, testable statements
- [ ] Contradictions identified and resolved
- [ ] Chunking strategy prepared for Tier-2 knowledge (if RAG)
- [ ] Persona voice defined with positive AND negative example

**A — Architect the Injection Layers**
- [ ] System Prompt: Role + Identity + Tier-1 + Hard Rules + Examples
- [ ] RAG: Tier-2 domain knowledge, semantically chunked with metadata
- [ ] Few-Shot: 3-5 demonstrations (standard + edge + boundary)
- [ ] Context Engineering: User-specific data, session state, live info

**F — Few-Shot Calibration**
- [ ] 2-3 standard examples written
- [ ] 1-2 edge case examples written
- [ ] 1 negative/boundary example written (if critical failure mode exists)
- [ ] Each example uses Tier-1 knowledge correctly
- [ ] Examples show DIFFERENT query types, not rephrased same query

**T — Test the Feynman Way**
- [ ] 5-10 standard case tests run
- [ ] 3-5 edge case tests run
- [ ] Contradiction probes: attempted to break hard rules with clever inputs
- [ ] Knowledge application tests: questions requiring multiple knowledge items
- [ ] Every failure documented with: exact input, failure type, root cause
- [ ] Iterate until failure rate is acceptable

### Step 4 — DELIVER AND DOCUMENT

- [ ] Deliver the complete system (prompt + RAG schema + examples)
- [ ] Include the Failure Current table (see [resources/FAILURE-CURRENT.md](resources/FAILURE-CURRENT.md))
- [ ] Set review trigger: "Review after 20 production interactions"
- [ ] Mark as living iteration with version number

## The System Prompt Template

Use this 5-layer architecture for every system prompt:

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
    RULE 1: [Specific, testable, unconditional]
    RULE 2: [Specific, testable, unconditional]
    RULE 3: [Specific, testable, unconditional]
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

## The 8 AI Teaching Principles — Quick Reference

Apply these when writing ANY content destined for an AI context:

| # | Principle | One-Line Rule |
|---|---|---|
| 1 | Retrieval Architecture | Label everything. Put critical info first. Never bury rules in prose. |
| 2 | Spaced Reinforcement | Critical rules appear in rules section AND examples AND style section. |
| 3 | Cognitive Load | 5-7 major sections max. 7 sub-items max per section. Move rest to RAG. |
| 4 | Dual Encoding | Every rule has a rule statement + a matching example. Both required. |
| 5 | Interleaving | Place rules adjacent to their application examples, not separated. |
| 6 | Mastery Gating | Mark hard rules [ABSOLUTE]. Separate from soft guidelines visually. |
| 7 | Contradiction Elimination | Audit for conflicts before deployment. No yield point on this. |
| 8 | Feynman Test | Test with APPLICATION scenarios, never "do you understand?" |

## The Knowledge Architecture Pyramid

Information at higher layers always wins in conflicts:

```
  ┌─────────────────────┐
  │  ROLE & IDENTITY    │  ← Highest priority. Non-negotiable.
  ├─────────────────────┤
  │  HARD RULES         │  ← Override everything below.
  ├─────────────────────┤
  │  CORE KNOWLEDGE     │  ← 5-10 items, always present.
  ├─────────────────────┤
  │  FEW-SHOT EXAMPLES  │  ← How to apply the knowledge.
  ├─────────────────────┤
  │  DYNAMIC KNOWLEDGE  │  ← RAG / Context. Retrieved per query.
  └─────────────────────┘
```

## Failure Diagnosis

When an AI isn't using custom knowledge correctly, diagnose with this table:

| Symptom | Root Cause | Fix |
|---|---|---|
| Generic answers, ignores custom knowledge | Knowledge buried in long prompt | Move Tier-2 to RAG; label Tier-1 explicitly |
| Quotes verbatim instead of synthesizing | No synthesis examples | Add 2-3 few-shot examples showing synthesis |
| Contradicts itself across sessions | Conflicting rules or chunks | Run contradiction probe audit |
| Right knowledge, wrong context | No scope labels | Add "When user asks about X, apply..." |
| Breaks rules under clever prompting | Rules not marked absolute | Add [ABSOLUTE] labels + boundary example |
| RAG retrieves wrong chunks | Chunks too large or topics bleed | Re-chunk at semantic boundaries |

> For the full 9-row failure current table with detailed corrections, see [resources/FAILURE-CURRENT.md](resources/FAILURE-CURRENT.md).

## Resources

- [Full CRAFT walkthrough with worked example](examples/worked-example.md)
- [Complete failure current + audit cycle](resources/FAILURE-CURRENT.md)
- [RAG chunking strategy reference](resources/RAG-ARCHITECTURE.md)
- [Scaling guide: single AI → organization](resources/SCALING.md)

## Run Tracker — Copy This Checklist

After every customization, paste and complete:

```markdown
## Customization Run — [DATE]

**Target:** [What AI is being customized]
**Knowledge DNA completed:** [ ] Yes / [ ] Partial — gaps: ___
**Injection method(s):** [ ] System Prompt  [ ] RAG  [ ] Few-Shot  [ ] Context Engineering

### CRAFT Phases
- [ ] C — Knowledge DNA clarified
- [ ] R — Information restructured for AI
- [ ] A — Injection layers assigned
- [ ] F — Few-shot examples calibrated
- [ ] T — Feynman Test suite passed

### Test Results
- Standard cases: ___/___  passed
- Edge cases: ___/___ passed
- Contradiction probes: ___/___ held
- Failures documented: [ ] Yes

### Delivery
- [ ] System prompt delivered
- [ ] RAG knowledge base built (if applicable)
- [ ] Failure current table included
- [ ] Review trigger set: [trigger]
- [ ] Version: Iteration ___
```
