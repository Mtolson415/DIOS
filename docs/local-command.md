# Local Command — sandbox prototype case study

**Version 0.1.0 · host-tested prototype; not deployed or production-certified**

The design problem is simple: how can a local AI assistant perform a bounded diagnostic and let its owner observe real activity without granting arbitrary host shell access?

## Scope

The clean-room prototype is a deliberately narrow local MCP tool service. It exposes four operations: status, list synthetic text samples, read a named sample, and run one fixed harmless Python diagnostic. The owner manually activates a short, time-limited session; the interface is intended to expose visible activity and a stop control. No cloud account, proprietary protocol, unrestricted shell or privileged host mount is required by the design.

![System architecture with Local Command as a separate bounded execution capability](diagrams/system-architecture.svg)

## Proposed local architecture

```mermaid
flowchart LR
  O[Human owner] --> A[Manual activation]
  A --> G[Scoped session]
  C[Local MCP client] --> B[stdio MCP bridge]
  B --> S[Authenticated Unix socket]
  G --> S
  S --> W[Allowlisted sandbox worker]
  W --> F[Synthetic workspace]
  W --> L[Redacted activity output]
  O --> R[Stop or revoke]
  R --> G
```

An isolated rootless container and visible terminal/launcher are intended deployment controls, not verified implementation results. The model cannot enable its own session.

## Verified test results

Initial isolated tests: 8 passed; 1 live Unix socket test skipped because the environment did not permit socket creation. On December 26, 2026 the same recorded archive checksum was matched on the DIOS Linux host, and the test suite was rerun in a temporary directory. **All 9 tests passed, including the live socket/MCP test.** The temporary test did not install the service or modify existing running containers.

| Test | Observed result |
| --- | --- |
| Incorrect token rejected | Pass |
| Unsafe or out-of-scope paths denied | Pass |
| Fixed diagnostic and MCP dispatch | Pass |
| Live Unix socket, diagnostic output and revocation | Pass |
| MCP method/argument validation | Pass |
| Incorrect private-directory permissions refused | Pass |
| Redacted logging | Pass |
| Arbitrary shell request refused | Pass |
| Synthetic workspace list/read | Pass |

These are narrow regression tests, not proof of production isolation. No direct connection to the live reasoning agent, full container boundary, desktop activation or remote desktop control is claimed.

## Next acceptance gates

1. Select and pin a trusted Python base image; build offline from admitted image content where available.
2. Inspect rootless container network, read-only root, capabilities, intended mounts, SELinux behavior and absence of privileged host interfaces.
3. Verify real owner-only activation, observable diagnostics, stop, session expiry and denial after revocation.
4. Validate GNOME launcher/toggle behavior against the actual shell version; do not leave unsafe autostart or unvalidated extensions active.
5. Confirm other services remain unchanged and exercise rollback.
6. Exercise a scoped synthetic MCP request through the selected AI client; verify denial and cancellation paths.

Only after these tests should a reusable source release be considered. License and public code review are separate decisions. This is a documentation case study, not an installable public package.

[Evidence](status.md) · [Governance](governance.md) · [Synthetic workflow](synthetic-workflow.md)
