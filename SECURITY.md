# Security and scope

DIOS is presently a public architecture and evidence repository. It is not a deployed public service or a production security tool.

Do not submit credentials, private records, personal vault content, model weights, configuration secrets or device-specific operational details in public issues or pull requests. Report architectural concerns with sanitized examples. Never perform security testing against systems without authorization.

The intended design uses local-first processing, scoped access, deterministic policy and human approval, bounded tool execution, independent verification, and reversible knowledge changes. These are design requirements, not a certification or guarantee. Current evidence and outstanding acceptance checks are described in [status](docs/status.md) and [governance](docs/governance.md).

No general software license has been selected; this repository documents the architecture, not permission to redistribute unpublished implementation.
