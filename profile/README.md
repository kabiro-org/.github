<p align="center">
  <a href="https://kabiro.org">
    <img src="https://raw.githubusercontent.com/kabiro-org/.github/main/profile/banner.png" alt="Kabiro — The Sovereign Open Software Factory" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/kabiro-org/kabiro"><img alt="License: Apache-2.0" src="https://img.shields.io/badge/License-Apache_2.0-3f5e63.svg" /></a>
  <a href="https://github.com/kabiro-org/kabiro/releases"><img alt="Releases" src="https://img.shields.io/github/v/release/kabiro-org/kabiro?include_prereleases&color=3f5e63" /></a>
  <a href="https://github.com/kabiro-org/kabiro/discussions"><img alt="Discussions" src="https://img.shields.io/badge/Community-Discussions-3f5e63.svg" /></a>
  <a href="https://kabiro.org"><img alt="Website" src="https://img.shields.io/badge/Website-kabiro.org-1d211d.svg" /></a>
</p>

### What is Kabiro?

**Kabiro** is a self-hosted, requirements-first **Open Software Factory** for Kubernetes. Teams author and approve specifications, coding agents implement changes inside isolated **gVisor + Substrate** Workspaces, and exact-commit verification plus independent App QA review gate every change before explicit human Delivery approval.

- **Human-in-the-Loop by design:** Requirements are manual by default; reading or saving never starts inference. People approve specs and delivery.
- **Hardened Kubernetes Workspaces:** Direct native Project containers (no nested Docker or host sockets), durable `MEMORY` / `ROOTFS` Suspend & Resume, browser Theia IDE, live App Previews, and real-time Yjs collaboration.
- **Open & Sovereign:** **Apache-2.0** licensed, **zero telemetry**, signed multi-arch (`arm64` & `amd64`) OCI images and Helm charts with Cosign + SBOM + SLSA provenance, and an independent EU Codeberg mirror.
- **Remote MCP:** Connect local coding agents (OpenCode, Claude Code, Codex) to Kabiro's remote compute over user OAuth PKCE without importing personal credentials.

### Repositories

| Repository | Purpose |
| --- | --- |
| **[`kabiro-org/kabiro`](https://github.com/kabiro-org/kabiro)** | Core platform, Solid 2 desktop UI, Go Substrate/runtime services, and Helm chart |
| **[`kabiro-org/.github`](https://github.com/kabiro-org/.github)** | Organization profile, brand assets, and shared community health defaults |

### Ecosystem & Governance

- **Security:** Report vulnerabilities privately via [GitHub Security Advisories](https://github.com/kabiro-org/kabiro/security/advisories/new) or `security@kabiro.org`.
- **Contact:** `hello@kabiro.org` · [GitHub Discussions](https://github.com/kabiro-org/kabiro/discussions)
- **Methodology & Enterprise Advisory:** Built alongside [Agentic Enterprise Architecture](https://agentic-enterprise-architecture.com/en/).

### Why “Kabiro”?

Named after *Kabeirô* (sea nymph and consort of Hephaestus, god of the forge) and the *Kabeiroi* of Greek antiquity — divine master smiths and protectors of seafarers. Kabiro unites both archetypes for modern engineering: **disciplined craft** inside isolated Kubernetes Workspaces and **safe navigation** through clear governance and human approval gates.
