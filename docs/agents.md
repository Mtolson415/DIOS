# Agent responsibilities and shared services

![Agent responsibility map](diagrams/agent-roles.svg)

Agent names describe durable responsibility boundaries. A named role may invoke several models; several roles may share one model service. Responsibilities are not permissions, runtime availability, or proof of deployment.

## Established design roles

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

## Extensions under architecture review

These roles appear in the consolidated master design, but the final responsibility register is still being reviewed. They are not deployed services or additional permission grants.

| Proposed role | Purpose |
| --- | --- |
| Haniel | Consented perception and multimodal understanding |
| Uriel | Independent evidence evaluation and verification |
| Zadkiel | Privacy classification, redaction and minimized disclosure |
| Sandalphon | Safe environment/device integrations and authorized sensing |
| Barachiel | Creative and artifact workflows |

The underlying privacy and independent verification capabilities are required in the architecture even if the final agent assignment changes. They can be provided as deterministic or separately evaluated shared services.

## Shared services are not agents

Model inventory, resource allocation, identity, policy enforcement, events, task state, storage, secrets, scheduling, audits, tests, health metrics and backup are infrastructural responsibilities. These should not be implemented as unconstrained language-model prompts. A specialist proposes operations; enforcement happens at the boundary.

## Illustrative cooperation

- **Knowledge:** Jophiel requests admitted evidence from Metatron; Sopheriel preserves the permitted source; the human reviews a proposed knowledge update where required.
- **Engineering:** Jophiel proposes a scoped repository task; Raguel authorizes the capability; Raziel works in an isolated workspace; test results support independent review.
- **Operations:** Cassiel schedules an approved health check; Raphael observes service state; a suggested repair is evaluated before any consequential action.
- **Communication:** Gabriel captures only opt-in input or returns approved output; no role can independently choose to disclose private information externally.

These examples are design intentions. See [implementation status](status.md) and [governance](governance.md).
