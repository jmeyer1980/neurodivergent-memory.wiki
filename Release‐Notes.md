# Release Notes

> Back to [[Home]]

Release history for the Neurodivergent Memory MCP Server.

---

## v0.1.3 — 2026-03-28

> **First fully successful multi-channel release in this project lifecycle.**

### Delivery Channels

Release 0.1.3 completed publication across all four target channels:

| Channel | Package / Image |
|---|---|
| npm | `@jmeyer1980/neurodivergent-memory@0.1.3` |
| GitHub Release Assets | Tagged release with checksum artifacts |
| Docker Hub | `jmeyer1980/neurodivergent-memory:0.1.3` |
| GitHub Container Registry (GHCR) | `ghcr.io/jmeyer1980/neurodivergent-memory:0.1.3` |

### Supply-Chain and Integrity Controls

This release established the following supply-chain controls:

- **Provenance-aware npm publishing** — package published with attestation metadata.
- **Package and container attestations** — both npm and container images include provenance attestations.
- **Checksum generation** — release artifacts include checksums for integrity verification.
- **Multi-architecture container builds** — images built for `linux/amd64` and `linux/arm64`.

### Operational Lessons Incorporated

The release process surfaced and resolved the following issues:

#### npm Immutability on Reruns
npm does not allow republishing an existing version. The workflow now detects an already-published version and skips publish without failing the run.

#### 2FA / EOTP Behavior in Automation
npm's enhanced OTP (EOTP) requirements surfaced in automation context. Resolved by configuring automation-mode token handling appropriately.

#### Main / Release Branch Synchronization
Release-branch commits were not always reflected back to `main`. The workflow now includes an automatic release-branch sync step on version tags.

#### GHCR Package Visibility
GHCR images were published but not publicly visible due to missing `packages: write` permission in the workflow. Resolved by adding the required permission and ensuring GHCR is included in the publication matrix.

### Workflow Hardening Summary

| Fix | Effect |
|---|---|
| Automatic release-branch sync on version tags | `main` and release branches stay in sync after every release |
| Rerun-safe npm publish skip | Reruns do not fail on already-published versions |
| GHCR publication with required permissions | Container images are publicly visible on GitHub Packages |

---

## Agentic Value — v0.1.3 State

### Current Strengths

- Single-agent memory workflows
- Structured reflection and recall
- Early-stage multi-agent experiments

### Current Constraints

The project remains pre-1.0 and is not yet suitable for high-criticality production workloads due to gaps in:

- Concurrency control
- Durability and recovery guarantees
- Observability and operations telemetry
- Orchestration-native control surfaces

---

> See also: [[Architecture]] · [[Roadmap]] · [[White-Paper]]