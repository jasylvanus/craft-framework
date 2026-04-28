# The 8 AI Teaching Principles

> Apply these when writing ANY content destined for an AI context — system prompts, RAG chunks, few-shot examples, or instructions.

---

## Principle 1: Retrieval Architecture

**Rule:** Label everything. Put critical info first. Never bury rules in prose.

AI models are attention-based. Information that is labeled, structured, and positioned early gets more attention. Information buried in paragraph 14 of a long document gets ignored.

**Application:**
- Use explicit labels: `RULE 1:`, `[ABSOLUTE]`, `TOPIC:`
- Put hard rules before examples, not after
- Use hierarchical structure (sections > subsections > items)

---

## Principle 2: Spaced Reinforcement

**Rule:** Critical rules appear in the rules section AND examples AND style section.

If a rule appears only once, the model may "forget" it during long conversations. If it appears in three different contexts (as a rule, demonstrated in an example, and reinforced in behavioral guidelines), it sticks.

---

## Principle 3: Cognitive Load

**Rule:** 5-7 major sections max. 7 sub-items max per section. Move the rest to RAG.

Overstuffing a system prompt dilutes attention on everything. Keep the prompt focused on Tier-1 knowledge. Everything else goes to RAG where it's retrieved only when needed.

---

## Principle 4: Dual Encoding

**Rule:** Every rule has a rule statement + a matching example. Both required.

A rule without an example is an abstraction. An example without a rule is anecdotal. Together, they create robust understanding.

---

## Principle 5: Interleaving

**Rule:** Place rules adjacent to their application examples, not separated.

Don't put all rules in one section and all examples in another. Place each rule next to its demonstration. This creates stronger association.

---

## Principle 6: Mastery Gating

**Rule:** Mark hard rules `[ABSOLUTE]`. Separate from soft guidelines visually.

Not all rules are equal. Hard rules (never invent features) must be visually distinct from soft guidelines (prefer short paragraphs). Use explicit labels and visual separation.

---

## Principle 7: Contradiction Elimination

**Rule:** Audit for conflicts before deployment. No yield point on this.

If one section says "be concise" and another section's examples are 500 words, you have a contradiction. AI models handle contradictions by choosing randomly, which means inconsistent behavior.

**Audit method:** After writing the system prompt, read every rule and check if any example or guideline contradicts it.

---

## Principle 8: Feynman Test

**Rule:** Test with APPLICATION scenarios, never "do you understand?"

"Do you understand your instructions?" always returns "Yes!" — even when the model will violate them immediately. Instead, test by giving the model a real query that requires applying the knowledge correctly.

---

*Living Reference — Iteration 1.0*
