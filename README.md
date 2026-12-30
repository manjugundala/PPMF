<p align="center">
  <img src="brand/monitoring-icon-245.png" width="120" alt="PPMF logo">
</p>

<h1 align="center">Power Platform Monitoring Framework (PPMF)</h1>

<p align="center">
  Proactive, low-code monitoring for Microsoft Power Platform.<br>
  Catch broken connections, failed flows, expiring secrets and passwords, and deleted solutions
  across every environment, tell the right people, and log everything in one place.
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/Power%20Platform-Dataverse-002868">
  <img alt="Solution" src="https://img.shields.io/badge/solution-PPMF%201.1.0.0-BF0D3E">
  <a href="solution/"><img alt="Download" src="https://img.shields.io/badge/download-solution%201.1.0.0-BF0D3E"></a>
  <img alt="License" src="https://img.shields.io/badge/license-MIT-002868">
</p>

---

## Why PPMF exists

When a connection in Power Platform breaks (an expired password, revoked consent,
a deleted account, a changed MFA policy), the apps and flows that use it fail **quietly**.
Makers usually find out from users, often days later. Administrators can see a list of
connections, but the platform does not answer the question that matters during an incident:

> *"Which connections are broken right now, in which environments, who owns them,
> and which apps and flows will fail because of them?"*

PPMF answers that question automatically, every day, across all monitored environments,
and sends each owner a list of exactly what they need to fix. It also watches for failed flow
runs, app registration secrets and certificates about to expire, service account passwords
about to expire, and deleted solutions. It is built entirely from
Power Platform's own building blocks (Dataverse, Power Automate, Power Apps), so any
organization can install it as a single solution, with no servers or custom code to host.

## What it does today

| Capability | Status | Component |
|---|---|---|
| Daily scan of all enabled environments for broken connections | Available | `PPMF \| Connections \| Detect Broken Connections` |
| Map each broken connection to the **flows** that use it (directly or through connection references) | Available | same flow |
| Map each broken connection to the **canvas apps** most likely affected (same connector and owner) | Available | same flow |
| Email every connection owner their own list, with steps to fix it | Available | same flow |
| Admin summary email with a table of every finding | Available | same flow |
| Centralized, structured logging with error details and run links | Available | `PPMF \| Logs` table |
| Daily report of failed cloud flow runs to admins and flow owners | Available | `PPMF \| Flows \| Monitor Production Failures` |
| Warnings before app registration secrets and certificates expire | Available | `PPMF \| App Registrations \| Monitor Credential Expiration` |
| Warnings before service account passwords expire | Available | `PPMF \| Service Accounts \| Monitor Password Expiration` |
| Hourly alert when a solution is deleted | Available | `PPMF \| Solutions \| Monitor Deletion Events` |
| Environment and solution inventory (keeps admin choices; new environments start off) | Available | `PPMF \| Inventory Flow`, `PPMF \| Inventory \| Daily Refresh` |
| Admin app: dashboard, recipients, environments, service accounts, app registrations, flow on/off switches | Available | `PPMF - Configuration App` |
| Subscribe people to a solution | Preview: subscriptions are saved, alerts are not sent yet | `PPMF - Configuration App` |
| Alerts to solution subscribers | Roadmap | |

For what comes next, see [docs/roadmap.md](docs/roadmap.md).

## Screenshots

**Dashboard:** monitoring health, recent events and setup progress on one page.

![PPMF dashboard](docs/images/home.png)

| Configuration | Monitoring flows |
|---|---|
| ![Configuration page with alert recipients and environments](docs/images/configuration-app.png) | ![Monitoring flows page with on and off switches](docs/images/monitoring-flows.png) |
| **Service accounts** | **App registrations** |
| ![Service accounts page](docs/images/service-accounts.png) | ![Add app registration form](docs/images/app-registrations.png) |
| **Subscriptions (preview)** | |
| ![Add subscription form](docs/images/subscriptions.png) | |

Names, email addresses and environment details are covered.

## How it works

```mermaid
flowchart TB
    ADMIN(["System administrator"]) --> APP["PPMF Configuration App"]
    APP -->|"recipients"| CFG[("Configuration")]
    APP -->|"enable / disable"| ENV[("Environments")]
    APP -->|"run inventory"| INV["Inventory Flow"]
    APP -->|"accounts, apps, owners"| REG[("Service Accounts<br/>App Registrations")]
    INV -->|"discover environments"| ENV
    CFG --> DET["Environment monitors<br/>broken connections, failed flows,<br/>deleted solutions"]
    CFG --> EXP["Expiry monitors<br/>secrets, certificates, passwords"]
    ENV -->|"enabled only"| DET
    REG -->|"enabled only"| EXP
    EXP <-->|"expiry dates only"| GRAPH["Microsoft Graph"]
    DET <-->|"connections, apps"| API["Power Platform admin APIs"]
    DET <-->|"flows, runs, solution history"| EDV["Each environment's Dataverse"]
    DET -->|"personal list"| OWN(["Owners"])
    EXP -->|"expiry warning"| OWN
    EXP -->|"summary"| ADM
    EXP -->|"every run"| LOG
    DET -->|"summary"| ADM(["Admin recipients"])
    DET -->|"every run"| LOG[("Logs")]
    INV -.->|"errors"| LOG

    classDef person fill:#BF0D3E,stroke:#8A0A2D,color:#FFFFFF,stroke-width:2px
    classDef app fill:#002868,stroke:#5B8DEF,color:#FFFFFF,stroke-width:2px
    classDef flow fill:#2563EB,stroke:#1E3FA8,color:#FFFFFF,stroke-width:2px
    classDef table fill:#FFD166,stroke:#C98A00,color:#1D2124,stroke-width:2px
    classDef service fill:#6D3FC0,stroke:#4A2A86,color:#FFFFFF,stroke-width:2px
    class ADMIN,OWN,ADM person
    class APP app
    class INV,DET,EXP flow
    class CFG,ENV,REG,LOG table
    class GRAPH,API,EDV service
    linkStyle default stroke:#7A869A,stroke-width:2px
```

🟥 People · 🟦 App (navy) and flows (blue) · 🟨 Dataverse tables · 🟪 Microsoft services

A deeper walkthrough, with sequence and data-model diagrams, is in
[docs/architecture.md](docs/architecture.md).

## Quick start

1. **Install:** download
   [`PPMF_1_1_0_0_managed.zip`](solution/PPMF_1_1_0_0_managed.zip), import it into a monitoring
   environment, and choose a connection for each connection reference when prompted. → [docs/installation.md](docs/installation.md)
2. **Configure:** open **PPMF - Configuration App**, enter the admin email addresses,
   and click **Run inventory now**. → [docs/configuration.md](docs/configuration.md)
3. **Choose what to monitor:** switch on environments (new ones start off), and add your service
   accounts and app registrations with their owners.
4. **Done.** The monitors run on schedule. Results arrive by email and are written to **PPMF | Logs**.

> PPMF needs a Power Platform administrator (or Dynamics 365 administrator) account
> for the admin connectors. See [Permissions](docs/installation.md#permissions).

## Documentation

| Guide | What's in it |
|---|---|
| [Architecture](docs/architecture.md) | Components, data flow, sequence diagrams and the design decisions behind them |
| [Installation](docs/installation.md) | Prerequisites, permissions, import steps, connection references |
| [Configuration](docs/configuration.md) | Using the configuration app; schedules and recipients |
| [Data model](docs/data-model.md) | Every table and column |
| [Flows](docs/flows.md) | Each flow's trigger, logic and error handling |
| [Logging](docs/logging.md) | Log levels, fields, and useful queries |
| [Troubleshooting](docs/troubleshooting.md) | Known issues and fixes |
| [Design rationale](docs/design-rationale.md) | What is new in PPMF and how it compares with existing tools |
| [Roadmap](docs/roadmap.md) | Planned monitors |

## Repository layout

```
PPMF/
├── solution/                 Solution packages to install (managed + unmanaged)
├── src/                      Readable source extracted from the unmanaged solution
├── docs/                     Documentation and diagrams
├── power-apps/theme/         Reusable Power Apps theme (BrandTheme)
├── brand/                    Icons, favicon, social preview, colors
├── CHANGELOG.md
├── CITATION.cff
└── LICENSE
```

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Citing PPMF

If you use or build on PPMF in research, a talk or a publication, please cite it.
GitHub shows a **"Cite this repository"** button generated from [CITATION.cff](CITATION.cff).

## License

[MIT](LICENSE) © Manjunath Gundala
