# Scaling Guide — Single AI to Organizational Infrastructure

> How to scale AI knowledge customization from one assistant to an enterprise knowledge system. Referenced from [SKILL.md](../SKILL.md).

---

## Tier 1 — Single AI, Single Domain

The full CRAFT framework. One system, one purpose, one team managing it.

**The single truth:** *"The Knowledge DNA schema is the specification. The test suite is the acceptance criteria. Nothing ships until it passes."*

**What you need:**
- One system prompt (5-layer architecture)
- One RAG knowledge base (if Tier-2 knowledge exists)
- One test suite (standard + edge + contradiction probes)
- One owner responsible for accuracy

---

## Tier 2 — Multiple AI Assistants, Shared Knowledge Base

When multiple AI assistants need to draw from the same knowledge.

### Architecture

```
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  Assistant A     │  │  Assistant B     │  │  Assistant C     │
│  (Sales Bot)     │  │  (Support Bot)   │  │  (Internal Q&A)  │
│  Own system      │  │  Own system      │  │  Own system      │
│  prompt + voice  │  │  prompt + voice  │  │  prompt + voice  │
└────────┬─────────┘  └────────┬─────────┘  └────────┬─────────┘
         │                     │                     │
         └─────────────────────┼─────────────────────┘
                               │
                    ┌──────────┴──────────┐
                    │   SHARED RAG        │
                    │   Knowledge Base    │
                    │   (with role-       │
                    │    specific         │
                    │    metadata tags)   │
                    └─────────────────────┘
```

### Key Principles

- **Share knowledge through RAG; individualize through system prompts.** One massive shared system prompt = failure.
- **Role-specific filtering:** Metadata tags identify which assistant accesses which chunks.
- **Unified test suite** with role-specific test cases per assistant.
- **Central knowledge ownership:** One team owns the RAG knowledge base; individual teams own their system prompts.

### Tier 2 Checklist

- [ ] Shared RAG knowledge base built with role metadata
- [ ] Each assistant has its own system prompt (identity + hard rules)
- [ ] Cross-assistant contradiction check completed
- [ ] Unified test suite includes per-role test cases
- [ ] Knowledge ownership model documented

---

## Tier 3 — Organizational AI Knowledge Infrastructure

When AI knowledge must scale across teams, domains, and time.

### Structural Requirements

| Requirement | Why It's Non-Negotiable |
|---|---|
| **Knowledge Versioning** | Every change versioned with rollback capability. A bad update must be reversible. |
| **Ownership Model** | Every chunk has a named owner. Unowned knowledge decays into inaccuracy. |
| **Retrieval Monitoring** | Log which chunks are retrieved, which are never called, which are retrieved incorrectly. |
| **Contradiction Detection** | Scan for semantic contradictions as the knowledge base grows (similarity search + human review). |
| **Deprecation Protocol** | Clear process for retiring outdated knowledge. Never just add new on top of old. |

### Counterweight Currents — Levees Against Organizational AI Failure

| Risk at Scale | Counterweight Mechanism |
|---|---|
| Knowledge base grows without governance | Every chunk must have an owner and a review date — undated knowledge is deprecated automatically |
| System prompts accumulate until contradictory | Quarterly system prompt audit with contradiction probe test suite |
| AI behavior drifts as context engineering changes | Maintain a behavioral regression test suite — run on every update |
| Fine-tuning used because it feels "more powerful" | Mandate RAG-first for knowledge; reserve fine-tuning for behavioral style only |
| Knowledge treated as static after deployment | Build the Audit Cycle into the engineering sprint cadence — not optional maintenance |
| Individual teams inject conflicting knowledge | Central knowledge governance council with clear decision rights over Tier-1 and Tier-2 |

### Tier 3 Governance Checklist

- [ ] Knowledge versioning system in place (Git, database versioning, etc.)
- [ ] Every chunk has: owner, review date, source, priority
- [ ] Retrieval monitoring dashboard active
- [ ] Quarterly contradiction probe audit scheduled
- [ ] Deprecation protocol documented and enforced
- [ ] Central governance council established with decision rights
- [ ] Behavioral regression test suite maintained
- [ ] Fine-tuning approval gate in place (RAG-first mandate)
