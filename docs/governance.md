# Security, governance and human authority

DIOS treats the human as the ultimate authority. The goal is not a model that supervises itself, but a system that makes the responsibilities of the operator, model, tool, runtime and verifier explicit.

![Governed request lifecycle](diagrams/request-lifecycle.svg)

## A01 · Raguel design requirements

A01 · Option D approved · 2026-12-27. Raguel reads LUMINARY and applies deterministic policy. Advisory intelligence may explain or propose changes. Independent controls enforce decisions at tool, service and OS boundaries. Compare OPA and Cedar against the same tests before selecting one primary engine.

Inputs include authenticated ADAM instructions, MUNDO boundaries, agent identity, requested operation, data class, risk and budget. Return scoped decisions, reasons, expiry and policy version to Cassiel, gateways and action-capable services. Allow revocation, suspension, termination of unauthorized work and inspection of security metadata.

Raguel cannot rewrite LUMINARY, expand its privileges, browse arbitrary private content, obtain unrestricted root access, permanently disable auditing or override the human stop. Enforcement changes require independent review and authorization.

Acceptance tests — disconnect inference and networking. Confirm local policy and stop controls still work. Deny unauthorized actions, reject expired and revoked grants after restart, preserve audit evidence and require authorized recovery.

### Operating states

- Normal — apply standard policy
- Restricted — reduce privileges
- Isolated — suspend external communication
- Quarantine — contain selected workloads
- Preservation — protect evidence and recovery state
- Emergency stop — suspend execution and revoke active grants
- Recovery — restore verified components under authorization

### Approved capabilities

1. Deterministic policy enforcement
2. Least-privilege authorization
3. Capability-based access control
4. Individual agent identities
5. Temporary authorization grants
6. Dynamic permission revocation
7. Context-aware authorization
8. Information classification enforcement
9. Data disclosure controls
10. Human approval workflows
11. Hardware-backed authentication
12. Emergency global suspension
13. Tamper-evident audit records
14. Policy version control
15. Policy simulation before deployment
16. Separation of duties
17. Agent isolation and quarantine
18. Resource budget enforcement
19. Inherited permission restrictions
20. Constitutional compliance testing
21. Governance drift detection
22. Offline policy enforcement
23. Recovery and fail-safe operation
24. Human-readable authorization explanations

## A05 · Mikael design requirements

A05 · Option D approved · 2026-12-27. Mikael protects authorized systems using defensive telemetry and scoped evidence. Keep essential detection, local logging and policy enforcement independent of inference, network access and Metatron. Raguel controls grants. Raphael coordinates recovery, Raziel prepares fixes, Uriel verifies results and Metatron receives sanitized briefs.

M0 records, M1 investigates within scope and M2 alerts automatically. M3 permits reversible containment under standing policies. M4 requires explicit approval for consequential changes. M5 requires an authorized emergency policy. Preserve evidence and ADAM recovery access. No self-granted privileges.

DIOS-wide post-quantum requirement — apply from design through release. Use native post-quantum protection or a mandatory approved post-quantum wrapper for services without native support. Verify both endpoints and every network leg. Block unprotected transfers and silent classical fallback. A gateway only covers the protected segment. Keep unsupported services local and isolated until coverage is verified.

Track key establishment, authentication, artifact signatures and backup key protection separately. Use maintained implementations of standardized algorithms such as ML-KEM (FIPS 203) for key establishment and ML-DSA (FIPS 204) or SLH-DSA (FIPS 205) for signatures. A transport wrapper does not upgrade stored signatures. Record coverage, gaps, owners and test evidence.

Acceptance tests — confirm offline alerting with inference disabled. Verify that a missing wrapper or unsupported negotiation blocks transfer. Check signature validation and backup restore independently. Publish verified coverage only after tests pass.

### Approved defensive capabilities

1. Continuous security telemetry
2. File integrity monitoring
3. Configuration drift detection
4. Asset inventory
5. Software inventory
6. Dependency security assessment
7. Container runtime monitoring
8. Network anomaly detection
9. DNS security monitoring
10. Authentication anomaly detection
11. Privilege change monitoring
12. Certificate expiration management
13. Cryptographic configuration inventory
14. Post-quantum protection enforcement and migration tracking
15. Secrets exposure detection
16. Data loss prevention
17. Prompt injection detection
18. Memory poisoning detection
19. Model integrity verification
20. MCP permission auditing
21. Agent behavioral monitoring
22. Supply-chain integrity verification
23. Threat intelligence ingestion
24. Detection rule management
25. Security event correlation
26. Incident timeline reconstruction
27. Digital forensic evidence preservation
28. Automated incident classification
29. Reversible containment
30. Recovery coordination
31. Security posture scoring
32. Compliance assessment
33. False-positive evaluation
34. Defensive control validation
35. Security reporting dashboard
36. Continuous defensive improvement proposals

## A06 · Ezrael — authorized security testing

A06 · Option D approved · 2026-12-27. Ezrael conducts authorized security testing in an isolated laboratory. Mikael owns operational defense. Each engagement needs explicit targets, permitted actions, exclusions, owner, time window, evidence rules and stop conditions. Approval of a design does not authorize a deployment or test.

Use independent lab identities, disposable environments and separated networks. No inherited production credentials, automatic scope expansion or default third-party access. Raguel enforces scope, expiry and emergency stop. Require native post-quantum protection or a verified wrapper for transfers under A05.

Preserve reproducible evidence with test IDs, versions, expected and observed results, scope references and uncertainty. Transfer only approved, minimized reports. Mikael receives findings, Raziel prepares fixes and Uriel independently verifies remediation.

Acceptance tests — use synthetic fixtures to verify scope denial, expiry, cancellation, report redaction, offline operation, isolation and clean restoration. An incomplete run cannot be marked passed.

### Approved laboratory capabilities

1. Isolated research environments
2. Explicit assessment scope registry
3. Disposable virtual machines
4. Synthetic security test datasets
5. Defensive control validation
6. Software behavior analysis
7. Authorized reverse engineering
8. Digital forensic reconstruction
9. Memory forensic analysis
10. Network evidence analysis
11. Dependency integrity assessment
12. Container isolation verification
13. Configuration baseline evaluation
14. Supply-chain assurance
15. AI safety evaluation
16. Prompt-injection resistance testing
17. Memory integrity validation
18. Agent authorization testing
19. MCP boundary validation
20. Model provenance verification
21. Post-quantum interoperability testing
22. Cryptographic inventory validation
23. Certificate lifecycle validation
24. Detection coverage measurement
25. False-positive analysis
26. Incident simulation
27. Recovery exercise coordination
28. Evidence preservation
29. Independent remediation verification
30. Security research knowledge management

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

## D08 · Speech, screen and physical devices

D08 · Option D approved · 2026-12-27. Raguel checks observe, interpret, remember, share and act independently for each sensor. Gabriel handles speech, Haniel perception and Sandalphon device interaction. Zadkiel minimizes data, Metatron retains permitted context, Raphael monitors sensor health and Uriel verifies consequential actions.

P0 disables capture. P1 manual activation is the default. P2 grants a scoped session. P3 permits approved local ambient awareness. P4 permits only individually authorized automations. Wake words require opt-in. Continuous microphone, selected screen and camera access require session approval. Require revocable location consent, per-device sensor access and scoped desktop control.

Require explicit authorization or an approved automation for communications. Require fresh confirmation for purchases and financial actions and fresh authenticated confirmation for physical security controls. Bound robotic actions and provide emergency stop. Design interfaces on the Z13 and defer physical embodiment.

Acceptance tests — verify offline operation, indicators, session expiry, retention limits and immediate stop with simulated devices. Confirm that observation alone cannot authorize storage, disclosure or action.

### Approved design capabilities

1. Offline speech recognition
2. Offline speech synthesis
3. Wake-word engine
4. Conversational interruption
5. Multilingual interaction in English and Spanish
6. Consented speaker differentiation
7. Screen understanding
8. Accessibility integration
9. Multimodal fusion of authorized inputs
10. Environmental context
11. Sensory abstraction
12. Ephemeral sensory buffers
13. Privacy zones
14. Visible capture indicators
15. Universal sensory kill switch
16. Consent dashboard with expiration
17. Sensor provenance
18. Physical device abstraction
19. Spatial awareness
20. Simulated device environment
21. Attention management
22. Sensory confidence scoring
23. Spoofing resistance against recordings and displayed instructions
24. Embodiment framework

## D09 · Engineering and independent verification

D09 · Option D approved · 2026-12-27. Jophiel interprets requirements. Uriel defines independent acceptance criteria before Raziel implements in an isolated workspace. Mikael reviews defensive security, Ezrael stays within separately authorized research, and Remiel simulates consequences. Uriel verifies the exact candidate. Raguel enforces promotion policy. Raphael monitors and rolls back. Jeremiel reviews outcomes, Sopheriel preserves evidence, Metatron links knowledge and Ariel allocates resources.

Enforce creation, verification, authorization and recovery independently, even when models are shared. A change cannot approve itself. Invalidate approval when the reviewed artifact changes. Test both controls with a modified candidate and retain rejected evidence.

E0 allows analysis. E1 allows scoped documentation and isolated experiments. E2 allows verified reversible improvements under standing authorization. E3 requires explicit deployment approval or a narrow release policy. E4 requires fresh ADAM approval for identity, permission and security architecture changes. E5 requires protected constitutional review for LUMINARY, sovereignty and governance.

Apply the same controls to improvements in prompts, models, skills, tools, memory, architecture and scheduling. Governance changes are proposals for human review only. Protect evaluation criteria, rollback and human control.

### Approved engineering capabilities

1. Independent acceptance criteria
2. Disposable development environments
3. Reproducible builds
4. Artifact provenance
5. Automated regression testing
6. Property-based testing
7. Mutation testing
8. Performance benchmarking
9. Dependency and supply-chain monitoring
10. Software bill of materials
11. Infrastructure as code
12. Shadow deployment
13. Canary deployment
14. Automated rollback
15. Architecture decision records
16. Technical debt registry
17. Independent model review
18. Protected verification datasets
19. Behavioral drift detection
20. Resource regression detection
21. Change impact analysis
22. Engineering knowledge graph
23. Release evidence packages
24. Continuous improvement proposals

## Release and failure behavior

- No silent escalation to administrative tools, a larger permission scope, or a cloud provider.
- Missing or unsupported policy → deny; failed verification → review; unavailable capacity → defer or return a bounded failure.
- Retry must be deliberate, idempotent where possible and time-limited.
- Operator stop overrides queues and active grants. Verify stop behavior rather than trusting UI state.
- Keep public docs and sample code independent of private histories, actual personal knowledge, device inventory and operational secrets.

[Publication policy](publication.md) · [Local Command case study](local-command.md) · [Status](status.md)
