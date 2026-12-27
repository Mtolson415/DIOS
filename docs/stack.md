# Local inference and implementation stack

The stack is modular: the model service answers an inference request; orchestration, policy, retrieval, tool execution and verification are separate responsibilities. Model names refer to candidates or the observed local baseline, not endorsements or a redistribution license.

![Deployment topology](diagrams/deployment-topology.svg)

## Current foundation and intended components

| Capability | Baseline or candidate | Status |
| --- | --- | --- |
| General reasoning | Jophiel / GPT-OSS-class reasoning via llama.cpp and Vulkan | Local service health observed; exact model benchmarks require repeatable evidence |
| Model runtime | Ollama | Service version endpoint observed |
| Interaction | Open WebUI | Service health observed |
| Engineering | Qwen coding-family candidates; VS Code / OpenCode-compatible workflow | Selected direction; no integrated Jophiel-to-editor claim |
| Knowledge | Local Markdown/Obsidian, admitted-source retrieval; later embedding/reranking and hybrid search | Limited retrieval prototype; semantic retrieval planned |
| Isolated tools | Local Command stdio MCP bridge; evaluation of Open Terminal for richer scoped execution | Nine host tests passed; container and UI acceptance pending |
| Web research | SearXNG and a controlled browser with explicit network policy | Candidate, not integrated |
| Multimodal perception | Specialist vision-language models | Candidate, not integrated |
| Voice | Compare Whisper / alternative ASR and local TTS runtimes | Earlier file-based baseline; current Linux end-to-end acceptance pending |
| Creative media | ComfyUI and compatible specialist models | Candidate, not integrated |
| Workflow scheduling | Durable queue, approved hooks/webhooks, n8n or compatible local workflow adapter | Planned |
| External apps | MCP capability adapters behind a policy gateway | Planned |
| Operations | Rootless Podman, service health, dependency checks, backup and rollback | Local container foundation observed; full policy/runtime integration planned |

## A02 · Jophiel design requirements

A02 · Option D approved · 2026-12-27. Jophiel is a model-independent offline conversational assistant and reasoning coordinator. ADAM can select, pin and replace models globally, per conversation or per task. Prioritize local open-weight models, including models described as unrestricted or uncensored. Treat those labels as claims to evaluate. GPT-OSS-120B is one candidate. No checkpoint is mandatory.

Provide a visible model selector with automatic and manual modes. Show active checkpoint, backend, context budget, supported tools, memory estimate and local or remote status. Honor manual pins. If a model is unavailable, explain why and offer compatible alternatives. Never silently substitute a cloud model or widen disclosure.

Keep identity, authorized history, task state and source references outside the model. At a safe boundary checkpoint work, verify memory and tool compatibility with Ariel, recheck Raguel grants and rebuild only permitted context. Warn before truncation or loss of features. On failure preserve the conversation and offer rollback. Never replay a completed action.

Accept ADAM and Gabriel requests, authorized Haniel observations, Metatron evidence, policy and model metadata. Answer directly or delegate the smallest adequate plan through Cassiel. Submit uncertain conclusions to Uriel. Propose memory changes and automations. Challenge assumptions, preserve disagreements and label uncertainty. No self-grants, impersonation, unrestricted private data access, governance changes or self-approval.

Acceptance tests — run offline, restart, retrieve permitted memories and switch between two local checkpoints mid-conversation. Verify the pin, citations, task continuity, denial of unauthorized tools, cancellation and recovery after failure. Test a smaller context and unsupported tools. Benchmark factual accuracy, confidence calibration, unnecessary refusals on benign tasks, delegation, latency and peak memory.

### Approved capabilities

1. Persistent conversational identity
2. Cross-session continuity
3. Dynamic context assembly
4. Context compression with source preservation
5. Adaptive reasoning depth
6. Intent classification
7. Ambiguity detection
8. Clarification management
9. Dynamic agent selection
10. Parallel specialist delegation
11. Dependency-aware task decomposition
12. Deterministic tool selection
13. Multimodal reasoning
14. Multilingual communication
15. Confidence calibration
16. Independent answer verification
17. Contradiction detection
18. Evidence-backed response generation
19. Hallucination mitigation
20. Alternative hypothesis generation
21. Counterfactual reasoning
22. Causal reasoning
23. Personal teaching and tutoring modes
24. Adaptive communication style
25. Proactive assistance under approved policies
26. Context-aware interruption management
27. Model-independent identity portability
28. Cross-model response comparison
29. Structured research workflows
30. Resource-aware reasoning
31. Offline documentation retrieval
32. Long-running objective management
33. Human feedback integration
34. Self-evaluation and improvement proposals
35. Cognitive workload management
36. Conversation branching and restoration

## Model selection

Choose a model for a role using the actual checkpoint, format, quantization, license, supported backend, context budget, memory demand, reliability and task quality. The system should not assume a model supports vision, tools or a native context length just because the family name suggests it.

- A resident reasoning model can own the foreground session while smaller specialist models handle high-volume classification, embeddings or autocomplete.
- Heavy code, vision, reranking, speech and creative models are on-demand or allocated to supporting nodes after validation. A named role does not require its own resident large model.
- Local model assets have a catalog entry with provenance, version, license and checksums. Keep infrequently used assets offline; load or promote frequently used models based on measured demand.
- Benchmark prompt processing and generation separately; test filled input windows, output allowance, context retention and failure behavior. Measure memory peak, thermal behavior, speed and concurrent workload impact.

A previously observed Vulkan path is viable; alternative accelerated backends require stability validation. No public throughput or context-length guarantee is established by the health endpoint.

## D04 · Approved design requirements

D04 · Option D approved. Require local-first inference and offline operation. Zadkiel classifies inputs and derivatives. Public data is eligible for approved providers, internal requires sanitization and approval, private defaults to local, restricted stays isolated locally, and sacred requires explicit human approval even locally. Raguel requires explicit disclosure approval or a narrow standing grant. Local failure never authorizes export.

Ariel predicts demand and manages resident, warm, dynamic and cold models. Protect interactive work and memory reserves. Evict idle models first, checkpoint active tasks before unloading or defer. Track provider eligibility, quotas and cost. Preview and log disclosures. Recheck portable context before transfer. Test offline recovery, zero unauthorized egress and safe resumption under pressure.

### Approved capabilities · 2026-12-27

- Airplane mode blocks external traffic and preserves offline work.
- Disclosure preview shows the exact outbound payload and destination.
- Provider registry tracks capabilities, eligibility, retention and cost.
- Token economy tracks quota, availability and spend.
- Predictive loading anticipates model demand within memory reserves.
- Graceful degradation switches to smaller eligible local models or defers work.
- Disclosure ledger records authorized transfers without duplicating sensitive payloads.
- Context portability preserves task state across model changes and rechecks disclosure grants.

## Resource and task scheduling (proposed)

The router evaluates role, sensitivity, latency requirements, context size, runtime availability, resource limits and cost policy. Schedule small tasks to suitable local models, preserve foreground resources and defer heavy background work during constrained conditions. Cancel and checkpoint where safe, avoid double-loading a heavy resident unnecessarily, and record runtime selection and failure details.

## Optional cloud execution

Cloud is disabled for a request unless policy permits it. Eligibility requires a reviewed provider, explicit data class and destination, minimized inputs, known cost policy, bounded retries and verified returned output. A model's confidence does not authorize disclosure. No automatic paid-provider fallback.

## Historical architecture

The November 2026 plan emphasized a Qwen-heavy exclusive slot, local embeddings and reranking, anonymization/guard models, and a privacy gateway for eligible free-tier cloud routing. These remain candidate design ideas, not current deployed commitments. [Historical stack](history/2026-11-stack.md) and [voice migration research](voice-migration.md) are retained for traceability.

[Architecture](architecture.md) · [Governance](governance.md) · [Evidence](status.md)
