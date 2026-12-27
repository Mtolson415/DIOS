# Agent responsibilities and shared services

![Agent responsibility map](diagrams/agent-roles.svg)

Agent names describe durable responsibility boundaries. A named role may invoke several models; several roles may share one model service. Responsibilities are not permissions, runtime availability, or proof of deployment.

## D01 and D02 decisions

ADAM is the human operator. A digital twin cannot authorize actions. MUNDO defines the operating world and its boundaries. LUMINARY holds protected principles and distinguishes evidence from predictions. Raguel enforces policy. ADAM can stop work. Detailed amendment and cancellation rules remain open.

D02 · Option D approved · 2026-12-26. Define 18 roles and activate only the team each task needs. Models may be shared. Temporary workers expire with their task. Uriel verifies outcomes independently. Version capability changes and require regression tests, approval and rollback before promotion.

## A01–A10

| Role | Responsibility | Initial design capability and boundary |
| --- | --- | --- |
| Raguel | Governance and protection | Deterministic policy, capability authorization, approvals and emergency stop; not model-issued admin privilege |
| Jophiel | Reasoning and coordination | Local general reasoning, context triage, planning and specialist routing; current inference service observed, integrated orchestrator not demonstrated |
| Raziel | Software engineering | Scoped repositories, code edits, infrastructure definitions, test and review; no uncontrolled host shell |
| Metatron | Knowledge and memory | Provenance, local source retrieval, linked notes, metadata and reversible knowledge edits; limited retrieval prototype |
| Mikael | Defensive cybersecurity | Authorized monitoring, defensive diagnosis, hardening and remediation recommendations |
| Ezrael | Authorized security research | Lawfully scoped isolated analysis, reverse engineering and passive research; no permission inferred from role |
| Gabriel | Voice and communication | Opt-in speech recognition, dictation and TTS; private input by default |
| Sopheriel | Documents and archives | OCR, archival records, classification, deduplication and source integrity |
| Cassiel | Time and scheduling | Durable queues, schedules, deadlines, retries, reminders and cancellation |
| Raphael | Health and recovery | Diagnostics, telemetry, capacity, backup and restoration validation |

## A11–A18

| Role | Purpose |
| --- | --- |
| Haniel | Consented perception and multimodal understanding |
| Uriel | Independent evidence evaluation and verification |
| Zadkiel | Privacy classification, redaction and minimized disclosure |
| Sandalphon | Safe environment/device integrations and authorized sensing |
| Barachiel | Creative and artifact workflows |
| Remiel | Forecasting and simulation. Label scenarios and assumptions. |
| Jeremiel | Retrospective evaluation. Propose changes for review. |
| Ariel | Plan compute and model allocation within enforced limits. |

## Proposed acceptance tests for D02

1. LangGraph separates thread checkpoints from long-term memory. Crash after a write but before acknowledgement. Resume twice and verify one effect, no duplicate and no unapproved memory entry. If the outcome is uncertain, pause for reconciliation.
https://docs.langchain.com/oss/python/langgraph/persistence

2. OpenAI Agents SDK distinguishes checks on agent runs and tool calls. Revoke a parent grant while a child is offline. On reconnect, reject stale grants before any tool call. Fail closed when policy is unavailable. Record the task, worker, decision and policy version.
https://openai.github.io/openai-agents-python/guardrails/

3. CrewAI supports crew-wide request limits. Give sibling workers a shared budget for calls, memory, elapsed time and delegation depth. Force a retry loop and verify bounded termination. Compare peak memory and first-response latency for on-demand and persistent workers.
https://docs.crewai.com/en/concepts/crews

4. DIOS verification and learning. Give Uriel a plausible answer with a false citation. Require source inspection and block promotion on disagreement. Keep Remiel simulations separate from observations. Test rollback of a failed Jeremiel proposal.

## Shared services are not agents

Model inventory, resource allocation, identity, policy enforcement, events, task state, storage, secrets, scheduling, audits, tests, health metrics and backup are infrastructural responsibilities. These should not be implemented as unconstrained language-model prompts. A specialist proposes operations; enforcement happens at the boundary.

## Illustrative cooperation

- **Knowledge:** Jophiel requests admitted evidence from Metatron; Sopheriel preserves the permitted source; the human reviews a proposed knowledge update where required.
- **Engineering:** Jophiel proposes a scoped repository task; Raguel authorizes the capability; Raziel works in an isolated workspace; test results support independent review.
- **Operations:** Cassiel schedules an approved health check; Raphael observes service state; a suggested repair is evaluated before any consequential action.
- **Communication:** Gabriel captures only opt-in input or returns approved output; no role can independently choose to disclose private information externally.

These examples are design intentions. See [implementation status](status.md) and [governance](governance.md).
