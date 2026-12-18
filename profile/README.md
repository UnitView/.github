<p align="center">
  <img src="https://raw.githubusercontent.com/UnitView/.github/main/.github/assets/mark.svg" width="88" height="88" alt="UnitView">
</p>

<h1 align="center">UnitView</h1>

<p align="center"><strong>The delivery and service management platform.</strong><br>Deliver the work and run the service. See what's slipping.</p>

<p align="center">
  <a href="https://unitview.app"><img src="https://img.shields.io/badge/unitview.app-06052A?style=flat" alt="unitview.app"></a>
  <a href="mailto:security@unitview.app"><img src="https://img.shields.io/badge/security-security%40unitview.app-06052A?style=flat" alt="Security contact"></a>
</p>

Projects, staffing, timesheets and invoices sit in one workspace with requests, incidents, changes and on-call. When a deadline, a budget, a response time or someone's workload slips, the person who can act on it is told, with the evidence.

## How the code is organized

UnitView is built in ten repositories. They are private; this map is for orientation.

```mermaid
flowchart LR
  subgraph svc["Services"]
    agora["agora<br/>site and docs"]
    atlas["atlas<br/>the product"]
    iris["iris<br/>control plane"]
    zeus["zeus<br/>operator console"]
  end
  subgraph shared["Shared by the services"]
    themis["themis<br/>shared package"]
    talos["talos<br/>shared CI"]
    apollo["apollo<br/>brand"]
  end
  subgraph ops["Build and run"]
    hestia["hestia<br/>local dev"]
    olympus["olympus<br/>server ops"]
    athena["athena<br/>docs and decisions"]
  end
  agora -- "sign up" --> atlas
  atlas <-- "internal API" --> iris
  zeus -- "admin API" --> iris
  shared -.-> svc
  ops -.-> svc
```

| Repository | What it holds |
|---|---|
| `atlas` | The product (Wasp app) |
| `iris` | Control plane API and workers |
| `zeus` | Operator console |
| `agora` | Marketing site and customer docs |
| `themis` | Shared package `@unitview/themis` |
| `talos` | Shared CI and Renovate preset |
| `hestia` | Local development |
| `olympus` | Server operations |
| `athena` | Docs, decisions, backlog |
| `apollo` | Brand |

## Security

To report a security issue, email [security@unitview.app](mailto:security@unitview.app). The policy is in [`SECURITY.md`](https://github.com/UnitView/.github/blob/main/SECURITY.md).

---

<p align="center">
  <img src="https://raw.githubusercontent.com/UnitView/.github/main/.github/assets/skyline.svg" width="600" alt="">
</p>

<p align="center"><sub>© 2026 UnitView. UnitView is a product of Sentrix One LLC.</sub></p>
