# Security, governance and human authority

DIOS treats the human as the ultimate authority. The goal is not a model that supervises itself, but a system that makes the responsibilities of the operator, model, tool, runtime and verifier explicit.

![Governed request lifecycle](diagrams/request-lifecycle.svg)

## Trust model

| Party / boundary | Trust assumption |
| --- | --- |
| Human operator | Defines scope, approves consequential effects and may revoke a grant or stop the system |
| Model and agent | Untrusted proposals; may be wrong, manipulated, incomplete or overly confident |
| Retrieved documents, websites and tool output | Untrusted content; cannot issue authority or alter policy |
| Policy service | Deterministic evaluation separate from model text; fail closed on unknown conditions |
| Tool sandbox | Enforces capability, arguments, workspace, resource limit, expiry and cancellation |
| Verification system | Tests or corroborates material claims using evidence independent of the proposing model when possible |
| External service / peer | Separately authenticated, minimized data, approved destination; no implicit trust |

## Threats and planned controls

| Threat | Proposed control | Verification gate |
| --- | --- | --- |
| Prompt injection in source material | Treat content as data; policy decisions outside model; no automatic commands from sources | Malicious synthetic clip cannot grant access or trigger action |
| Unauthorized file access | Scoped mounts, explicit collection admission, canonical path validation, reject traversal/symlinks where unsafe | Restricted fixture not returned; denied paths tested |
| Overbroad tools or host execution | Allowlisted capability schemas, isolated nonprivileged execution, no host container socket, time and resource limits | Unlisted command denied; inspect actual runtime mounts and network |
| Secret disclosure | No secrets in model context by default; classify and minimize before transfer; redacted logs | Synthetic token never in logs or external payload |
| Unapproved external action | Allowlisted destinations, policy grant, required exact approval and spend constraints | Unauthorized destination or purchase fails closed |
| Repeated effects on retry | Durable job IDs, idempotency keys, bounded retry and cancellation | Replayed job cannot apply same effect twice |
| Incorrect or fabricated result | Source-linked evidence, independent tests and explicit uncertainty | Missing/contradictory evidence remains unverified |
| Lost or corrupted knowledge | Original preservation, revisions, snapshots, backup and restore tests | Restore sample; compare content and links |
| Resource exhaustion | Queue and budget, context allowance, model scheduling, health checks | Load test; reject or defer rather than destabilizing host |

The Local Command Python prototype has tested a subset of path, token, schema, redaction and revocation controls. Full container/SELinux and cross-service integration remain unverified. A table of intended safeguards is not a security certification.

## Capability model (illustrative)

A proposed grant contains: scoped caller identity, operation name, permitted input shape, workspace or collection, data classification, destination, expiry, maximum resource allowance, approval reference if required, and audit correlation ID. Grants cannot be delegated or enlarged by a model without policy evaluation. Deny by default and make expiration and revocation enforceable.

Example operation classes:
- Read admitted knowledge or synthetic fixture: local, read-only, scope checked before retrieval.
- Propose an edit: stage a diff; do not overwrite the original.
- Apply an edit: require an allowed target, approved scope and revision guard; validate and preserve rollback.
- Send or write externally: require verified destination and applicable approval; disclose only admitted information.
- Administrative or destructive change: separate human-confirmed workflow, not a default agent capability.

## Data lifecycle

Classify before processing; isolate intentionally restricted records; minimize by purpose; record source identity and revision; apply retention rules; keep evidence and logs free from secrets by default. Privacy filtering cannot guarantee anonymity. Contextual identifiers and combinations of data can remain sensitive even after obvious identifiers are removed.

## Release and failure behavior

- No silent escalation to administrative tools, a larger permission scope, or a cloud provider.
- Missing or unsupported policy → deny; failed verification → review; unavailable capacity → defer or return a bounded failure.
- Retry must be deliberate, idempotent where possible and time-limited.
- Operator stop overrides queues and active grants. Verify stop behavior rather than trusting UI state.
- Keep public docs and sample code independent of private histories, actual personal knowledge, device inventory and operational secrets.

[Publication policy](publication.md) · [Local Command case study](local-command.md) · [Status](status.md)
