# Metatron — knowledge, memory and evidence

Metatron is DIOS's knowledge subsystem. Its purpose is to organize user-owned knowledge, retrieve authorized evidence for local reasoning and make knowledge updates traceable. It is not a vault backup service, a public personal database or an automatic publisher.

![Metatron knowledge lifecycle](diagrams/metatron-pipeline.svg)

## Knowledge architecture

The proposed architecture uses local Markdown and Obsidian-compatible linked notes. The index is replaceable and derived from sources; the source store remains independently readable. Structured state can coexist with semantic retrieval only where sensitivity and access policy permit.

| Layer | Purpose |
| --- | --- |
| Capture inbox | Notes, offline captures, web clips, permitted documents, transcripts, repo references and model documentation |
| Staging | Preserve original, validate source, detect duplication, classify sensitivity, propose destination and tags |
| Knowledge | Stable note identities, typed metadata, relationship links and source-backed summaries |
| Indexes | Allowed collections only, keyword search, future embedding/reranking and graph references |
| Catalogs | Model families, variants, runtime compatibility, README/license records; repo identity, revision and evidence |
| Review | Conflicts, uncertainty, merges, proposed updates and human corrections |
| Publishing | Prepare a deliberate export from selected evidence; review exact external content before release |
| Recovery | Version records, source integrity, rollback, snapshots and tested backups |

## D05 · Approved memory design

D05 · Option D approved. Metatron maintains versioned claims with provenance. Obsidian is the human editing interface. Rebuild derived indexes from accepted versions. Preserve updates as history, invalidate errors, retract unsupported claims, honor forgetting, expire stale claims and hold unresolved conflicts for independent verification by Uriel.

The seven memory types are working, episodic, semantic, procedural, prospective, autobiographical and metacognitive. Sopheriel preserves permitted history, Zadkiel manages retention, Jeremiel reviews learning, Remiel isolates simulations and Raguel enforces access.

Acceptance test — correct one cited note, revoke it and restore a prior backup. Verify that no dependent result presents the obsolete claim as current or returns revoked content.

### Approved capabilities · 2026-12-27

- Bitemporal memory records when a claim applied and when DIOS learned it.
- Confidence decay prompts review of aging claims.
- Memory dependency graphs trace changes through embeddings, graphs, summaries, caches, digital twins, queued tasks and predictions. Block stale results until rebuilt or reviewed.
- Selective forgetting removes claims and derivatives under retention policy.
- Memory consolidation promotes recurring experiences only after review.
- Counterfactual isolation separates simulations from factual recall.
- Memory quarantine holds suspicious or conflicting claims for review.
- Restore reconciliation reapplies revocations before restored data becomes searchable.
- Memory inspection shows ADAM sources, revisions and reasons for a belief.
- Identity separation distinguishes explicit statements from inferred preferences.

## A04 · Metatron design requirements

A04 · Option D approved · 2026-12-27. Metatron maintains a portable knowledge system. Preserve readable originals and editable Markdown, version accepted claims in PostgreSQL, retain object references and evidence, journal changes and rebuild graph, temporal, full-text and vector indexes. Apply D05 memory and correction rules.

Accept Sopheriel records, explicitly approved notes, verified results and ADAM corrections. Stage permitted feeds and agent history separately from accepted claims. Classify source, interpretation, confidence, sensitivity, validity and retention. Keep observations, declarations, verified facts, inferences, hypotheses, predictions, simulations, disputes, superseded claims and revocations distinct.

Allow scoped reads, indexing, summaries, tagging, staged entries and approved reversible organization. Enforce retrieval permissions for Jophiel, Uriel and other clients. Version corrections. Require explicit authorization for permanent deletion and private publication. No blanket directory ingestion, privacy overrides or automatic promotion of generated claims.

Use a private research-interest registry for approved sources, scheduled collection and cited briefings. Track duplicates, conflicts, missing citations, stale claims, backlog, growth, retrieval quality, synchronization, storage, backup integrity and privacy coverage on a knowledge health dashboard.

Acceptance tests — read sources without a model or Obsidian, restore a verified backup to a clean environment, rebuild indexes, verify citations and confirm revoked content remains inaccessible across retrieval paths.

### Approved capabilities

1. Automatic knowledge ingestion
2. Multimodal document understanding
3. Optical character recognition
4. Audio and video transcription
5. Entity extraction
6. Entity resolution and alias management
7. Automatic relationship discovery
8. Semantic duplicate detection
9. Intelligent note consolidation
10. Dynamic taxonomy management
11. Automatic tagging
12. Contextual backlink generation
13. Orphaned knowledge discovery
14. Knowledge gap identification
15. Research recommendation generation
16. Citation verification
17. Source credibility evaluation
18. Contradiction resolution workflows
19. Hybrid semantic and keyword retrieval
20. Retrieval reranking
21. Query decomposition
22. Adaptive context generation
23. Cross-conversation continuity
24. Multilingual knowledge retrieval
25. Historical terminology preservation
26. Personal knowledge timelines
27. Geospatial knowledge relationships
28. Automated freshness assessment
29. Knowledge dependency tracking
30. Information lifecycle management
31. Offline corpus management
32. Knowledge portability and migration
33. Per-agent knowledge permissions
34. Retrieval quality benchmarking
35. Knowledge graph visualization
36. Automated knowledge health reports

## Proposed capture workflow

1. Save the unmodified input with source ID, capture time and provenance; keep original and derived content distinct.
2. Check sensitivity and permission before any model processing. Treat embedded instructions in clipped content as untrusted data.
3. Detect duplicates and propose a title, type, tags, links, destination and source-backed summary. A small local model can handle simple classification; larger reasoning is used where justified.
4. Stage the proposal rather than silently rewriting the original. If the classification is ambiguous, or a merge or sensitive change is proposed, send it to review.
5. Apply only approved or explicitly authorized low-risk changes. Verify metadata and links, retain a revision log and refresh permitted indexes.
6. Keep a failure record for unreadable sources and retry idempotently. A failed update restores the previous version.

## Metadata contract (synthetic example)

The following is illustrative only; it contains no real vault record.

```yaml
id: synthetic-lab-recovery-001
type: procedure
domain: infrastructure
status: reviewed
origin: synthetic-training-fixture
sensitivity: internal
verification: tested-example
tags:
  - tech/linux
  - workflow/recovery
source_id: synthetic-source-001
revision: 1
publish: false
```

Tags are for discovery, not authorization. Folder names and a `publish: false` property do not enforce access control. An indexing and retrieval policy must independently deny restricted records. A publishing tag routes a draft for review; it never approves external transfer.

## Model and repository catalogs

| Catalog | Fields (proposed) | Purpose |
| --- | --- | --- |
| Model family | Family, capabilities, source, license, version | Understand where a model fits |
| Model artifact | Variant, quantization, checksum, format, location reference | Select and reproduce a specific artifact without redistributing weights |
| Runtime test | Backend, runtime version, context, workload, memory, speed, limitations | Inform scheduling with observed evidence, not filename assumptions |
| Repository | Owner, repo, revision, license, README, related project and evidence | Connect local knowledge and code without mirroring private history |
| Workflow skill | Version, capability declaration, input/output, tests, review and rollback | Reuse approved instructions without automatic privilege |

Model files can remain in offline storage until frequently needed. The catalog is a reference rather than a duplicate of model weights or repositories.

## Retrieval and verification

A limited local retrieval prototype has exercised admitted summaries with source and rejection checks. The next step is to integrate through a scoped read capability rather than mounting the whole vault into the model runtime.

Planned retrieval pipeline:
- Interpret a read request and verify allowed collection access.
- Query local indexes with the least necessary scope; rank relevant results and retain source ID and revision.
- Return citations with admitted context and distinguish original evidence from generated summary.
- Refuse inaccessible material without revealing its contents or confirming its existence unnecessarily.
- Flag stale source references, contradictory claims, missing context and uncertain inference.

Semantic vector search, automated intake, live Jophiel integration and policy-enforced writes are planned; they are not asserted working here.

## Publication boundary

This public repository explains the architecture. It never backs up the vault, republishes private documents or links private repositories. Use synthetic notes and test fixtures for public demonstrations. Verify claim accuracy, license, private paths, credentials and hidden metadata before approving the exact public draft.

[Synthetic workflow and acceptance tests](synthetic-workflow.md) · [Governance](governance.md) · [Status](status.md)
