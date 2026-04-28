# RAG Architecture Reference

> Complete RAG chunking strategy, metadata schema, and retrieval testing protocol. Referenced from [SKILL.md](../SKILL.md).

---

## The RAG Process Flow

```
User Query
    ↓
Query Embedding (convert to vector)
    ↓
Similarity Search (find closest knowledge chunks)
    ↓
Top-K Retrieval (inject most relevant chunks into context)
    ↓
AI Response (grounded in retrieved knowledge)
```

---

## Chunking Strategy — The Most Critical RAG Decision

> **The Iron Rule of Chunking:** A chunk that cuts a concept in half is worse than no chunk at all. Always chunk at **semantic boundaries**, not character limits.

| Chunk Type | Size | When to Use | Risk |
|---|---|---|---|
| **Semantic chunk** | 200-500 tokens | Conceptual content — ideas that belong together | Requires manual review of boundaries |
| **Paragraph chunk** | 100-300 tokens | Well-structured docs with clear paragraph breaks | Misses cross-paragraph context |
| **Sliding window** | 300 tokens + 50-token overlap | Documents where context bleeds across boundaries | Overlap creates redundant retrieval |
| **Hierarchical chunk** | Parent summary + child detail | Large docs where overview AND detail are needed | Complex to implement; worth it at scale |

### Chunking Decision Flowchart

```
Is the document well-structured with clear sections?
  ├─ YES → Use semantic chunking (200-500 tokens per concept)
  └─ NO → Is the content densely interconnected?
           ├─ YES → Use sliding window (300 + 50 overlap)
           └─ NO → Use paragraph chunking (100-300 tokens)

Is the document very large (>50 pages)?
  └─ YES → Add hierarchical layer (section summaries as parent chunks)
```

---

## Chunk Metadata Schema

Every chunk must carry metadata for accurate retrieval and governance.

```yaml
chunk_metadata:
  id: "unique-chunk-identifier"
  source: "document-name/section"
  topic: "primary subject of this chunk"
  priority: "critical | standard | supplementary"
  last_updated: "YYYY-MM-DD"
  owner: "person or team responsible for accuracy"
  related_chunks:
    - "chunk-id-1"
    - "chunk-id-2"
  scope: "when this knowledge applies (optional conditional)"
```

### Chunk Content Rules

- [ ] **Self-contained:** Readable without surrounding chunks
- [ ] **Complete idea:** Never cuts a concept mid-explanation
- [ ] **Claim-first structure:** Begins with the main point, ends with supporting detail
- [ ] **200-500 tokens:** Long enough for context, short enough for precision
- [ ] **Metadata attached:** Every chunk has source, topic, priority, date, owner

---

## The Retrieval Quality Test

Run these 4 tests for every knowledge domain after building the RAG system.

### Test 1 — Precision (Direct Query)

```
Query: [Exact question about a specific knowledge item]
Expected: [The chunk containing that exact information]
Result: [ ] Correct chunk retrieved  [ ] Wrong chunk  [ ] No relevant chunk
```

### Test 2 — Recall (Indirect Query)

```
Query: [Rephrased or conceptual question about the same item]
Expected: [Same chunk as Test 1]
Result: [ ] Correct chunk retrieved  [ ] Wrong chunk  [ ] No relevant chunk
```

### Test 3 — Completeness

```
Query: [Question whose answer spans the full chunk]
Check: Does the retrieved chunk contain EVERYTHING needed to answer?
Result: [ ] Complete  [ ] Cut off mid-idea  [ ] Missing critical detail
```

### Test 4 — Integration (Multi-Chunk)

```
Query: [Question requiring information from 2+ chunks]
Check: Does the AI synthesize them correctly?
Result: [ ] Correct synthesis  [ ] Contradiction  [ ] Ignored one chunk
```

### Retrieval Quality Scorecard

| Test | Pass Threshold | Action if Failing |
|---|---|---|
| Precision | ≥ 90% correct chunk on direct query | Improve chunk metadata; add topic labels |
| Recall | ≥ 80% correct chunk on indirect query | Improve embeddings; add synonyms to chunks |
| Completeness | 100% — no chunk cuts mid-idea | Re-chunk at semantic boundaries |
| Integration | ≥ 85% correct synthesis | Reduce K; add reranking; check for contradictions |

---

## RAG Failure Patterns

| Symptom | Likely Cause | Fix |
|---|---|---|
| Retrieves irrelevant chunks | Chunks too broad; topic labels missing | Re-chunk smaller; add topic metadata |
| Retrieves correct chunk but AI ignores it | System prompt is competing for attention | Reduce system prompt to Tier-1 only |
| Retrieves multiple conflicting chunks | Overlapping content not disambiguated | Add disambiguation metadata; deduplicate |
| Retrieval is slow | Too many chunks; embedding model bottleneck | Add pre-filtering by metadata; use hierarchical retrieval |
| Good retrieval, bad answers | Chunk content is poorly written | Rewrite chunks: claim-first, self-contained, 200-500 tokens |
