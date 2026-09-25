# Govard

**Go-based Versatile Runtime & Development**

Professional-grade local development orchestrator engineered in Go — replaces legacy bash-based tools with a high-performance native binary that manages complex containerized environments.

## Key Features

- **Docker SDK Orchestration** — Direct Docker SDK integration for predictable lifecycle behavior
- **Framework Auto-Detection** — Automatically detects Magento, Laravel, Next.js, Drupal, and more
- **Local HTTPS & DNS** — Built-in Caddy proxy + dnsmasq + Root CA auto-trust for *.test domains
- **Remote Management** — Named remotes with scoped capabilities, SSH, sync, and audit logs
- **First-Class Deployment** — Framework recipe, atomic symlink swap or in-place publish, verification, rollback, a local sandbox rehearsal, and a toolchain-free CI deploy job
- **Database Tools** — Dump, import, query, live monitoring, and privacy filters
- **CLI + Desktop Parity** — Same core engine in both CLI and Wails Desktop app
- **Code Audit & Profiler**: phpcs + phpstan lint, pub/media webshell guard, diff-scoped PR runs, and Magento profiler capture

## Getting Started

- [Installation](Installation) — Install Govard on Linux or macOS
- [Getting Started](Getting-Started) — Create your first project
- [CLI Commands](CLI-Commands) — Full CLI reference

## Resources

- [Configuration](Configuration) — Project configuration guide
- [Remotes and Sync](Remotes-and-Sync) — Remote environments and sync workflows
- [Deployment](Deployment) — Deploy a git revision to a remote
- [Deployment Case Studies](Deploy-case-studies) — Worked setups: Luma, Hyvä, multiple themes, developer and production mode, symlinked and real webroots
- [Changelog](Changelog) — Release history

---

[GitHub](https://github.com/ddtcorex/govard) · [Releases](https://github.com/ddtcorex/govard/releases) · [MIT License](https://github.com/ddtcorex/govard/blob/master/LICENSE)
