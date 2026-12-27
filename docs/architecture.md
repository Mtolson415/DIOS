# System architecture

DIOS is a local-first intelligence architecture designed to help a human reason, retrieve evidence, plan and carry out bounded work. It is a modular composition of existing model runtimes, an interaction layer, local knowledge, shared services and a governance boundary rather than a single monolithic model.

![System architecture](diagrams/system-architecture.svg)

## Design goals and non-goals

- Keep the core assistant able to work locally; internet research and cloud execution are optional capabilities.
- Treat external content, tool responses and retrieved text as data, not authority.
- Give the human a clear path to inspect, approve, cancel and recover operations.
- Use language models where judgment or generation are helpful and deterministic software where enforcement, transactions or exact verification are required.
- Reuse model runtimes and tools instead of duplicating every application.
- Measure quality, reliability, resource use and isolation before broadening access.

DIOS does not promise perfect anonymization, unlimited context, uninterrupted operation, fully autonomous security remediation or general intelligence. A role definition does not establish an implemented agent.

## Logical planes

| Plane | Essential components | Boundary |
| --- | --- | --- |
| Interaction | Web interface, CLI, editor, optional voice and perception | Consent for captures and visible user controls |
| Intelligence | Reasoning model, specialist adapters, inference gateway, model selection | No direct unrestricted filesystem, network or host shell |
| Knowledge | Ingestion, local source store, metadata, retrieval, evidence and versioning | Admitted sources only; separate derived and original records |
| Trust | Identity, capability manifests, rules, approvals, redaction, audit | Deterministic allow/deny and revocation independent of the model |
| Execution | Queue, worker, isolated tool interface, retries, timeouts, cancellation | Bounded workspaces and authorized operations |
| Quality | Reproducible checks, evidence reconciliation, test registry | Independent of the proposing model where practical |
| Operations | Health metrics, resource arbitration, backup, recovery | No uncontrolled remediation or privilege escalation |
| Scale | Node identity, capacity discovery, placement, replication and optional cloud routing | Explicit admission, verified peer identity, approved destinations |

The first deployment is deliberately small: a local web interface and inference services. The **control and execution planes are planned**, with a limited local command sandbox and admitted-source retrieval prototype providing early evidence. See [status](status.md).

## Operating planes

D03 · Olamot is the distributed runtime formerly called GuardianAngel. Raguel governs it under LUMINARY within MUNDO. Foreground, continuous and background describe scheduling. Each worker must check authorization before action and honor cancellation across restarts. Distribution grants no additional authority.

D03 · Option D approved. DIOS draws on Kabbalah and the Sefirot. Olamot spans Atzilut (אצילות, intent), Beriah (בריאה, creation), Yetzirah (יצירה, planning) and Asiyah (עשייה, action). Neshamah names the three runtimes collectively. Nefesh (נֶפֶשׁ) handles foreground interaction and immediate action. Ruach (רוּחַ) handles continuous authorized awareness. Neshamah (נְשָׁמָה) handles background learning, integration and asynchronous work. Reflection is the fourth processing mode and runs on background Neshamah. Four worlds × four modes give 16 logical combinations across three runtimes.

Acceptance test for the design: disconnect a worker, revoke its task, then reconnect. Verify it cannot write or replay the cancelled action.

| Plane | Example activity | Scheduling intention |
| --- | --- | --- |
| Foreground | User conversation, coding, troubleshooting | Reserve interactive latency and useful context; admit only approved tasks |
| Continuous | Authorized health signals, event monitoring | Low-cost redacted state; throttle and pause; no unrestricted surveillance |
| Background | OCR, indexing, summaries, tests, backups and research | Durable jobs, bounded retries, checkpoints and resource-aware deferral |

A logical specialist can participate in any operating plane. These are modes of execution, not extra agents. Avoid keeping every large model resident; see [resource strategy](stack.md).

## Request and data flow

![Target request lifecycle](diagrams/request-lifecycle.svg)

1. **Intent:** A human request or previously approved event defines the scope and permitted effects.
2. **Context admission:** The retrieval layer checks a caller's allowed collections before providing source material. A model cannot enlarge the scope of its retrieval by asking.
3. **Plan:** The reasoning service proposes the needed operations, inputs, expected outcome and potential risks.
4. **Authorize:** A deterministic gateway evaluates identity, capability, data sensitivity, tool arguments, destination, expiry and required human approval.
5. **Dispatch:** A job is queued with a unique ID, bounded resources and a cancellation route. A scoped tool or specialist executes only the admitted operation.
6. **Verification:** The system collects relevant output and checks it against tests, sources, policy or external facts as appropriate. Failed or contradictory evidence returns to review.
7. **Record:** Only allowed evidence is retained. Proposed knowledge modifications use preview and validation before commit; originals and revisions remain recoverable.
8. **Return:** The interface explains what happened, what was not verified and what the operator can do next.

This sequence is an architecture contract, not a working integrated DIOS run.

## Deployment model

### D07 · Z13 independence and expansion

D07 · Option D approved · 2026-12-27. The Z13 is the sole DIOS compute node for now. Keep governance, identity, coordination, offline inference, local knowledge, recovery and baseline angel functions independent of future nodes. Defer cluster services, distributed databases and additional machines.

Design now for hardware abstraction, a single-node registry, capability discovery, resource telemetry, portable workloads, model and storage abstraction, service contracts, scheduling, stable node identities, data locality policies and repeatable benchmarks.

Review expansion when sustained memory use exceeds 85%, free storage drops below 20%, or repeated latency, model switching, backlog, concurrency, model capacity or availability problems justify it. Calibrate these initial triggers against measured workloads. Test offline operation and recovery before adding a node.

The following are approved design goals. Implement multi-node features when expansion is authorized.

- Compute elasticity
- Disconnected operation
- Workload migration
- Node trust classifications
- Hardware digital twin
- Predictive capacity planning
- Energy-aware scheduling
- Heterogeneous compute support
- Hardware retirement and access revocation
- Infrastructure simulation using recorded workloads
- Disaster recovery portability
- Dynamic role placement

### Deployment stages

![Deployment topology](diagrams/deployment-topology.svg)

**Baseline:** a Linux workstation hosts the interaction and local inference services. Rootless containers are the intended substrate for isolated service deployment. Local knowledge remains independent of the web interface so it can be read and maintained offline.

**Next:** separate policy enforcement, inference scheduling, durable task state, scoped tool execution and evidence logging. A separate process or sandbox should enforce a tool boundary rather than trusting application prompts alone.

**Later:** trusted support nodes can host scheduled workloads, persistent services or backups. Additional inference nodes and carefully approved external compute can extend capacity, but the minimum system should not depend on them. Local storage, peer networking and external providers are separate trust zones. No real node address, credentials, private paths or deployment configuration is needed to explain the design.

## Shared service contracts (proposed)

| Service | Input | Output or invariant |
| --- | --- | --- |
| Policy decision | Identity, requested capability, data classification, destination and conditions | Allow/deny plus bounded grant; unknown or excessive scope is denied |
| Inference router | Model role, task budget, context requirements and resource state | Selected allowed runtime/model or explicit inability to schedule |
| Job queue | Approved job manifest and resource budget | Durable status transitions, idempotency key, deadline, cancel token |
| Knowledge admission | Source ID, sensitivity, collection, revision and caller identity | Permitted evidence with provenance; rejected sources remain hidden |
| Tool broker | Capability grant and validated input | Scoped result plus redacted activity, timeout and revocation |
| Evidence and audit | Job ID, test results, source references and policy decisions | Reviewable records without retaining secrets by default |
| Recovery | Approved restore request and validated backup | Verification against original checksum, scoped rollback and documented result |

A conceptual job state machine is `proposed → authorized → queued → running → verifying → completed`. Any state may fail, and an eligible job may be cancelled; retry must not duplicate side effects. A terminal success state requires verification rather than a model assertion.

## D06 · Task delivery and recovery

D06 · Option D approved · 2026-12-27. Cassiel dispatches work, Raphael detects interruptions, Raguel revalidates authorization, Uriel verifies outcomes and Jeremiel reviews failures. If completion is uncertain, reconcile before retrying. Escalate unresolved outcomes to ADAM.

Preserve intent, expected outcome, authorization scope and expiry, dependencies, environment, LUMINARY policy version, attempts, completion evidence, recovery class, cancellation conditions and memory versions. Stop obsolete or revoked work.

R0 read-only — retry automatically within limits. R1 reproducible — restart safely. R2 reversible — verify state and resume from a checkpoint. R3 consequential — reconcile external effects and revalidate authority. R4 critical — require fresh human approval before repeating. R5 constitutional — halt for explicit ADAM intervention.

Acceptance test — simulate a lost acknowledgement after an external write. Verify one effect, reject stale workers, and confirm cancellation survives restart. Compare local and distributed delivery.

### Approved recovery capabilities

1. Durable execution journal preserves task history.
2. Distributed checkpointing saves resumable progress.
3. Idempotency keys identify the same operation across retries where supported.
4. Circuit breakers suspend failing dependencies.
5. Exponential backoff with jitter spreads bounded retries.
6. Dead-letter queue isolates persistent failures.
7. Transactional outbox commits state changes and pending events together.
8. Compensating transactions reverse eligible effects under valid authority.
9. Dependency-aware recovery rechecks downstream work.
10. Worker leases and fencing reject stale workers at the point of action.
11. Approval expiration prevents reuse of expired grants.
12. Resource-aware recovery checks power, memory and compute.
13. Failure simulation exercises controlled interruptions.
14. Recovery dashboard supports inspection, pause, resume and cancellation.
15. Experiential failure learning lets Jeremiel propose improvements for review.
16. Offline reconciliation resolves conflicts before disconnected nodes resume.
17. Emergency global suspension stops dispatch and revokes outstanding authority.
18. Recovery integrity verification rejects corrupt or inconsistent checkpoints.

## D11 · Creative work and 3D processing

D11 · Option D approved · 2026-12-27. Barachiel owns editable production files and separate previews. Cassiel queues work and Ariel protects interactive inference. Remiel runs isolated physics experiments. Uriel verifies source editability, export fidelity and simulation evidence separately. These are design requirements, not deployed features.

Preserve the brief, editable sources, intermediate files, seeds, model and tool versions, dependencies, rights, previews, exports and verification results. Prioritize governance, interaction, live edits, requested renders, background generation and experiments in that order.

1. Text-to-image generation
2. Reference-based image editing
3. Image-to-3D reconstruction
4. Text-to-3D generation
5. Parametric CAD generation
6. Procedural geometry
7. Material and texture synthesis
8. Photogrammetry
9. Point-cloud processing
10. Physics-based animation
11. Character rigging and animation
12. Environmental generation
13. Video generation and editing
14. Audio and original music production
15. Multimodal artifact editing
16. Interactive application generation
17. Virtual reality preparation
18. Augmented reality preparation
19. Digital twin visualization
20. 3D printing preparation
21. Engineering drawing generation
22. Automated rendering queues
23. Asset dependency management
24. Creative version control
25. Asset provenance and licensing registry
26. Spatial scene graphs
27. Simulation-to-render integration
28. Synthetic training data generation
29. Editable source preservation
30. Independent artifact validation

## Tradeoffs

Local inference limits dependency on outside providers but competes for finite memory and power. Cloud offloading can increase available capability but creates cost, privacy and availability dependencies. A unified schema simplifies coordination, while over-centralization can turn the policy or queue service into a single point of failure. DIOS should make these tradeoffs testable and explicit before scale.

[Architecture overview](../README.md) · [Agents](agents.md) · [Governance](governance.md) · [Status](status.md)
