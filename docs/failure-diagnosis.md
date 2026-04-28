# Failure Diagnosis — When AI Ignores Your Knowledge

> Use this reference when an AI isn't using custom knowledge correctly.

---

## Quick Diagnosis Table

| Symptom | Root Cause | Fix |
|---|---|---|
| Generic answers, ignores custom knowledge | Knowledge buried in long prompt | Move Tier-2 to RAG; label Tier-1 explicitly |
| Quotes verbatim instead of synthesizing | No synthesis examples | Add 2-3 few-shot examples showing synthesis |
| Contradicts itself across sessions | Conflicting rules or chunks | Run contradiction probe audit |
| Right knowledge, wrong context | No scope labels | Add "When user asks about X, apply..." |
| Breaks rules under clever prompting | Rules not marked absolute | Add `[ABSOLUTE]` labels + boundary example |
| RAG retrieves wrong chunks | Chunks too large or topics bleed | Re-chunk at semantic boundaries |
| Good in testing, fails in production | Test cases too similar | Expand with real user queries from production |
| Forgets knowledge after updates | Catastrophic forgetting from fine-tuning | Never fine-tune for knowledge — use RAG |
| Performance degrades as knowledge grows | Context flooding from too many chunks | Reduce K; add reranking layer; use hierarchical retrieval |

---

## The Diagnostic Process

### Step 1: Reproduce the Failure

Run the exact query that produced the bad output. Get a concrete, repeatable example.

### Step 2: Classify the Failure

- **Knowledge Failure:** AI doesn't have the right information
- **Retrieval Failure:** AI has the information but doesn't find it
- **Application Failure:** AI finds the information but applies it wrong
- **Rule Violation:** AI finds and understands the rule but breaks it under pressure

### Step 3: Apply the Fix from the Table

Each root cause has a specific fix. Apply it, then re-test with the original failing query AND 3 additional queries to check for regression.

### Step 4: Update the Test Suite

Every production failure becomes a test case. This prevents the same failure from recurring after future changes.

---

## The Self-Reference Trap

The most common debugging mistake: asking the AI if it's working correctly.

| Mode | Example | Status |
|---|---|---|
| Self-Assessment | "Is this correct?" | 🚫 **BANNED** — self-assessment tests persuasion, not accuracy |
| Self-Sourcing | "What source did you use?" | 🚫 **BANNED** — AI fabricates sources |
| Self-Interrogation | "Generate questions to disprove this" | ⚠️ **PERMITTED** — only with external answer verification |

---

*Living Reference — Iteration 1.0*
