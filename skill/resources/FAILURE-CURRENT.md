# Failure Current & Audit Cycle — Full Reference

> Complete failure recovery table and monthly audit protocol. Referenced from [SKILL.md](../SKILL.md).

---

## The Failure Current

This system expects failure. These are the recovery protocols.

| # | Failure Signal | Root Cause | Correction |
|---|---|---|---|
| 1 | AI ignores custom knowledge and gives generic answers | Custom knowledge is buried; attention is diluted by system prompt volume | Move to RAG; restructure system prompt to Tier-1 only; use explicit labels |
| 2 | AI quotes knowledge verbatim instead of synthesizing | No few-shot examples of synthesis behavior; model is using knowledge as source text | Add 2-3 examples showing how to synthesize information into a conversational response |
| 3 | AI contradicts itself across sessions | Conflicting rules or knowledge chunks | Audit system prompt for contradiction; test with contradiction probes; resolve before redeployment |
| 4 | AI applies knowledge correctly but in wrong context | Knowledge lacks scope labels — the AI doesn't know *when* a rule applies | Add conditional scope to each knowledge item: "When the user is asking about X, apply..." |
| 5 | AI breaks hard rules under clever user prompting | Rules are not marked as absolute; insufficient negative examples | Explicitly mark rules as `[ABSOLUTE — cannot be overridden]`; add boundary example showing correct refusal |
| 6 | RAG retrieves wrong chunks for ambiguous queries | Chunking is too large; topics bleed across chunks | Re-chunk at semantic boundaries; add disambiguation metadata to similar chunks |
| 7 | AI performs well in testing, fails in production | Test cases were too similar to training examples; edge cases were not covered | Expand test suite; include adversarial inputs; test with real user queries from production |
| 8 | Fine-tuned AI forgets previous knowledge after new fine-tuning | Catastrophic forgetting | Never fine-tune for knowledge — use RAG. Fine-tune only for stable behavioral style. |
| 9 | AI performance degrades as knowledge base grows | Retrieval K is too large; context is being flooded | Reduce K; add reranking layer; use hierarchical retrieval (summary first, detail on demand) |

---

## The AI Knowledge Audit Cycle

Run this after every significant change to the system.

### Monthly Audit Checklist

- [ ] Test all standard cases — has accuracy held?
- [ ] Test all edge cases — any new failure modes?
- [ ] Has any Tier-1 knowledge become outdated?
- [ ] Are there new contradiction risk areas after knowledge additions?
- [ ] Has user behavior revealed queries the few-shot examples didn't cover?
- [ ] Is RAG retrieval still accurate? (Run precision/recall spot checks)
- [ ] Has the AI's behavior drifted from the intended persona over time?
- [ ] What is the most common failure type this month? → Root cause analysis → fix

### Audit Decision Matrix

| Audit Finding | Action | Priority |
|---|---|---|
| Standard case accuracy dropped | Re-test specific cases; check if Tier-1 knowledge was inadvertently modified | 🔴 HIGH — fix immediately |
| New edge case discovered in production | Add to test suite; create new few-shot example if pattern is common | 🟡 MODERATE — fix this sprint |
| Tier-1 knowledge outdated | Update system prompt; re-run full test suite | 🔴 HIGH — stale knowledge = hallucination source |
| RAG retrieval accuracy declined | Check chunk boundaries; review embedding model performance; adjust K | 🟡 MODERATE |
| Persona drift detected | Compare recent outputs to baseline examples; tighten behavioral guidelines | 🟡 MODERATE |
| New contradiction introduced | STOP. Resolve before any other work. Run contradiction probes. | 🔴 CRITICAL — blocks all other work |
