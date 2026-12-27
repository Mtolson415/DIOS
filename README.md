![DIOS — Distributed Intelligence Operating System, an MT systems engineering project](docs/assets/dios-banner.png)

# Distributed Intelligence Operating System (DIOS)

**A local-first, human-governed AI platform in development.**

DIOS is an architecture for an assistant that can reason locally, retrieve trusted knowledge, use bounded tools and eventually coordinate specialized workloads across devices. Rather than sending every request to a hosted model, DIOS gives the operator control over where computation occurs, what information is disclosed and which actions are permitted.

The goal is a practical, modular intelligence environment: a conversational interface, a persistent knowledge layer, a model runtime, a governed execution plane and a verifiable path from a user request to a result. Optional cloud computation is an extension, not a prerequisite.

[Architecture](docs/architecture.md) · [Agent roles](docs/agents.md) · [Knowledge](docs/metatron.md) · [Governance](docs/governance.md) · [Inference](docs/stack.md) · [Roadmap](docs/roadmap.md) · [Evidence](docs/status.md)

## Architecture at a glance

[![DIOS system architecture: human authority, governance, local reasoning, knowledge, execution, shared services and optional compute](docs/diagrams/system-architecture.svg)](docs/architecture.md)

| Design principle | Engineering implication |
| --- | --- |
| Local-first | Local inference and authorized local retrieval remain useful without a hosted AI account. |
| Human authority | Model output is a proposal, never a permission grant. The operator retains approval and stop controls. |
| Separation of concerns | Models provide reasoning; deterministic services enforce identity, access, queueing and audit policy. |
| Modular specialization | Reasoning, coding, vision, speech, retrieval and creative work can use different models and runtimes. |
| Evidence before automation | Tool results and knowledge changes must carry provenance; independent checks precede release. |
| Recoverable operation | Scope actions, retain originals, use versioned changes and demonstrate rollback. |
| Incremental scale | A single Linux host is the first target; add trusted peers or approved cloud execution only when justified. |

## What exists today

This repository documents a **work in progress**. It is not a turnkey installation or an assertion that the complete agent system is running.

| Capability | Evidence as of December 26, 2026 |
| --- | --- |
| Local reasoning | Jophiel's llama.cpp inference service responded to its health endpoint. |
| Alternative model runtime | Ollama responded to its version endpoint. |
| Local interface | Open WebUI responded to its health endpoint. |
| Knowledge retrieval | A limited local Metatron prototype returned admitted source summaries and rejected restricted inputs in reported tests. Live agent integration is not demonstrated. |
| Bounded local tools | Local Command 0.1.0 passed all 9 Python tests on the Linux host, including the live Unix socket/MCP test and revocation. |
| Runtime isolation and GNOME UI | Rootless Podman container, SELinux boundary and GNOME toggle acceptance remain unverified. |
| Complete governed agent loop | Planned: authorization, dispatch, independent verification and reversible knowledge update. |
| Distributed and cloud routing | Planned; no production routing, privacy guarantee or measured savings claimed. |

[Read the evidence boundary and acceptance criteria →](docs/status.md)

## The intelligence layer

[![DIOS responsibility map showing the 18 approved design roles](docs/diagrams/agent-roles.svg)](docs/agents.md)

Jophiel provides the reasoning and coordination role. Metatron organizes the knowledge and memory layer; Raziel supports software engineering; Raguel defines the governance boundary. The other roles cover defensive security, scoped security research, communication, archives, time and recovery.

Agent names are **responsibilities, not separate mandatory model instances or unrestricted credentials**. [D02 option D](docs/agents.md) approves 18 roles, temporary workers, independent verification and reviewed capability changes. Deployment remains incremental.

## From a request to a verified outcome

[![Target lifecycle from intent through authorization, isolated execution, verification and reporting](docs/diagrams/request-lifecycle.svg)](docs/governance.md)

1. Interpret the request and retrieve only permitted context.
2. Propose a bounded plan and obtain required authorization.
3. Execute through an appropriately scoped tool or specialist.
4. Verify results against evidence and independent checks.
5. Record only approved evidence, return the outcome, and retain a way to stop or recover.

This is the **target** workflow. The local tool sandbox is a narrow tested prototype; integration with Jophiel, the policy gateway and the full runtime is still pending.

## Metatron: the knowledge subsystem

[![Metatron capture, staging, local processing, human review, retrieval, catalogs and publishing workflow](docs/diagrams/metatron-pipeline.svg)](docs/metatron.md)

Metatron is the knowledge and memory subsystem, not the entire operating system. It proposes a local Markdown/Obsidian knowledge layer with source-preserving ingestion, metadata, linking, admitted-source retrieval, and a separate review queue for publishing.

It is designed to connect notes, documentation, model records, repository references and evidence without turning the owner’s private vault into a public Git repository. **Only synthetic or deliberately reviewed artifacts belong in this public project.**

## Deployment and scale

[![Local trust zone, isolated tools, planned control services, optional trusted peers and gated external compute](docs/diagrams/deployment-topology.svg)](docs/stack.md)

The current local development foundation uses a Linux host, rootless Podman, llama.cpp, Ollama and Open WebUI. A planned shared runtime separates model scheduling, policy, durable jobs, tool identity and observability. Specialist models can be loaded when needed instead of requiring one large model per role.

External services, web access and additional compute nodes require explicit policy and testing. The design does not assume cloud availability or automatic paid fallback.

## Roadmap

[![Milestone gates: foundation, practical core, knowledge, governed runtime, distributed scale and research](docs/diagrams/roadmap.svg)](docs/roadmap.md)

The practical foundation comes first. Long-horizon Sovereign DIOS research is a separate conditional research direction, not evidence of a completed cognitive system or an AGI claim.

## Explore the engineering documentation

| Document | Contents |
| --- | --- |
| [System architecture](docs/architecture.md) | Service planes, lifecycle, trust boundaries, execution and deployment |
| [Agent responsibility map](docs/agents.md) | 18 approved responsibilities, acceptance tests and shared services |
| [Metatron knowledge layer](docs/metatron.md) | Intake, classification, metadata, retrieval, GitHub/model catalogs and publishing |
| [Security and governance](docs/governance.md) | Threat model, controls, tool permissions, data lifecycle and failure behavior |
| [Local inference and stack](docs/stack.md) | Model roles, resource scheduling, offline operation and validation |
| [Local Command case study](docs/local-command.md) | Scope, nine host tests, integration limitations and next acceptance checks |
| [Synthetic example](docs/synthetic-workflow.md) | Reviewable end-to-end target scenario and negative tests |
| [Roadmap](docs/roadmap.md) | Delivery gates, research lineage and priorities |
| [Project status](docs/status.md) | Evidence ledger and limits of claims |
| [Publication policy](docs/publication.md) | Public/private separation and evidence requirements |

The public repository preserves its original URL and independent history. It is intentionally documentation-first; no general-purpose agent implementation, private vault, model weights or live operational configuration is distributed. A software license has not yet been selected.

---

**Michael Tolson** · [Portfolio](https://miketolson.com/) · [GitHub](https://github.com/Mtolson415) · [LinkedIn](https://www.linkedin.com/in/tolsonm)
