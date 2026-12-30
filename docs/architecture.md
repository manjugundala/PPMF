# Architecture

PPMF is a single Dataverse solution (`PPMF`, publisher prefix `ppmf_`) made of eight
tables, cloud flows, one canvas app, and connection references. Nothing runs outside
Power Platform.

## Components

```mermaid
flowchart TB
    subgraph Solution["PPMF solution"]
        direction TB
        subgraph Tables
            T1[("ppmf_config<br/>PPMF | Configuration")]
            T2[("ppmf_environments<br/>PPMF | Environments")]
            T3[("ppmf_logs<br/>PPMF | Logs")]
            T4[("ppmf_emailtemplates<br/>PPMF | Email Templates")]
            T5[("ppmf_serviceaccount<br/>PPMF | Service Account")]
            T6[("ppmf_appregistration<br/>PPMF | App Registration")]
            T7[("ppmf_subscription<br/>PPMF | Subscription")]
            T8[("ppmf_finding<br/>PPMF | Finding (reserved)")]
        end
        subgraph Flows["Cloud flows"]
            F1["Inventory Flow + Daily Refresh"]
            F2["Connections | Detect Broken Connections"]
            F3["Flows | Monitor Production Failures<br/>Solutions | Monitor Deletion Events"]
            F4["App Registrations | Monitor Credential Expiration<br/>Service Accounts | Monitor Password Expiration"]
        end
        A1["PPMF - Configuration App"]
        subgraph Refs["Connection references"]
            R1["Microsoft Dataverse"]
            R2["Power Apps for Admins"]
            R3["Office 365 Outlook"]
            R4["Power Platform for Admins V2"]
            R5["HTTP with Microsoft Entra ID"]
        end
    end
    A1 --> T1 & T2 & T5 & T6 & T7
    A1 --> F1
    F1 --> T2 & T3
    F2 --> T1 & T2 & T3
    F1 -.-> R4 & R1
    F3 --> T1 & T2 & T3 & T4
    F4 --> T1 & T3 & T4 & T5 & T6
    F2 -.-> R1 & R2 & R3
    F3 -.-> R1 & R3
    F4 -.-> R1 & R3 & R5

    classDef app fill:#002868,stroke:#5B8DEF,color:#FFFFFF,stroke-width:2px
    classDef flow fill:#2563EB,stroke:#1E3FA8,color:#FFFFFF,stroke-width:2px
    classDef table fill:#FFD166,stroke:#C98A00,color:#1D2124,stroke-width:2px
    classDef service fill:#6D3FC0,stroke:#4A2A86,color:#FFFFFF,stroke-width:2px
    class A1 app
    class F1,F2,F3,F4 flow
    class T1,T2,T3,T4,T5,T6,T7,T8 table
    class R1,R2,R3,R4,R5 service
    linkStyle default stroke:#7A869A,stroke-width:2px
    style Solution fill:#F5F7FA,stroke:#002868,color:#1D2124
    style Tables fill:#FFF7DF,stroke:#C98A00,color:#1D2124
    style Flows fill:#E4EDFF,stroke:#2563EB,color:#1D2124
    style Refs fill:#EFE7FC,stroke:#6D3FC0,color:#1D2124
```

| Component | Type | Purpose |
|---|---|---|
| `PPMF \| Configuration` | Table | Framework settings (admin email recipients, last inventory run). One row named `Default`. |
| `PPMF \| Environments` | Table | One row per environment, with an **Enabled** switch that controls monitoring. |
| `PPMF \| Logs` | Table | Structured log of every run, warning and error. |
| `PPMF \| Email Templates` | Table | Optional email subjects and bodies. |
| `PPMF \| Service Account` | Table | Accounts whose passwords are watched, with owners. |
| `PPMF \| App Registration` | Table | App registrations whose credentials are watched, with owners. |
| `PPMF \| Subscription` | Table | Who follows which solution (alerts not sent yet). |
| `PPMF \| Finding` | Table | Reserved for future use. |
| `PPMF \| Inventory Flow` | Instant flow (Power Apps trigger) | Discovers environments and upserts them into **Environments**. |
| `PPMF \| Connections \| Detect Broken Connections` | Scheduled flow (daily) | Finds broken connections, maps their impact, notifies owners and admins, logs results. |
| `PPMF \| Flows \| Monitor Production Failures` | Scheduled flow (daily) | Reports failed cloud flow runs. |
| `PPMF \| App Registrations \| Monitor Credential Expiration` | Scheduled flow (daily) | Warns before secrets and certificates expire. |
| `PPMF \| Service Accounts \| Monitor Password Expiration` | Scheduled flow (daily) | Warns before passwords expire. |
| `PPMF \| Solutions \| Monitor Deletion Events` | Scheduled flow (hourly) | Alerts admins when a solution is deleted. |
| `PPMF \| Inventory \| Daily Refresh` | Scheduled flow (ships off) | Runs the inventory every day. |
| `PPMF \| Setup \| Initialize Framework` | Instant flow | Optional setup and validation. |
| `PPMF - Configuration App` | Canvas app | Dashboard and admin UI for every setting and monitor. |

## End-to-end: detecting broken connections

```mermaid
sequenceDiagram
    autonumber
    box rgba(37, 99, 235, 0.25) Flow
        participant S as Scheduler (daily)
        participant F as Detect Broken Connections
    end
    box rgba(255, 179, 0, 0.28) PPMF tables
        participant C as PPMF | Configuration
        participant E as PPMF | Environments
        participant L as PPMF | Logs
    end
    box rgba(109, 63, 192, 0.25) Microsoft services
        participant PA as Power Apps for Admins
        participant D as Environment Dataverse
        participant O as Office 365 Outlook
    end

    S->>F: Recurrence trigger
    F->>C: Read "Default" row (admin emails)
    F->>E: List environments where Enabled = Yes
    loop Each enabled environment (sequential)
        F->>PA: Get Connections as Admin
        F->>F: Keep connections whose status is not "Connected"
        alt Broken connections found
            F->>PA: Get Apps as Admin
            loop Each broken connection
                F->>F: Match apps by connector + owner
                F->>D: Connection references bound to this connection
                F->>D: Flows whose definition uses the connection or its references
                F->>F: Append finding (owner, error, apps, flows, fix link)
            end
        end
        Note over F,L: If anything in this environment fails,<br/>log an Error and continue with the next one
    end
    alt Findings exist
        F->>O: Summary table to admin recipients
        loop Each connection owner
            F->>O: Personal table + how to fix
        end
        F->>L: Warning "broken connections found" (+ findings JSON)
    else None
        F->>L: Info "no issues"
    end
```

### How impact is determined

Finding *which* apps and flows a broken connection affects is the core of PPMF.
Power Platform stores this relationship differently for flows and apps, so PPMF uses
two strategies:

```mermaid
flowchart LR
    BC["Broken connection<br/>(id, connector, owner)"]
    subgraph Flows
        CR["Connection references<br/>where connectionid = id"]
        WF["workflows (category 5)<br/>clientdata contains id<br/>OR any reference name"]
    end
    subgraph Apps
        AP["Apps as Admin<br/>connectionReferences contain connector<br/>AND owner = connection owner"]
    end
    BC --> CR --> WF
    BC --> WF
    BC --> AP

    classDef bad fill:#C2410C,stroke:#7C2D12,color:#FFFFFF,stroke-width:2px
    classDef service fill:#6D3FC0,stroke:#4A2A86,color:#FFFFFF,stroke-width:2px
    classDef flow fill:#2563EB,stroke:#1E3FA8,color:#FFFFFF,stroke-width:2px
    classDef app fill:#002868,stroke:#5B8DEF,color:#FFFFFF,stroke-width:2px
    class BC bad
    class CR service
    class WF flow
    class AP app
    linkStyle default stroke:#7A869A,stroke-width:2px
    style Flows fill:#E4EDFF,stroke:#2563EB,color:#1D2124
    style Apps fill:#E6EAF2,stroke:#002868,color:#1D2124
```

- **Flows (exact match).** Cloud flows store their connections in the `clientdata`
  definition of the Dataverse `workflow` row. Non-solution flows embed the connection
  name. Solution flows embed a connection-reference logical name, which PPMF resolves
  through the `connectionreference` table. Each flow is listed with its On/Off state.
- **Canvas apps (likely match).** App metadata records the connectors an app uses, not
  which user's connection it uses at run time. PPMF reports apps that use the same
  connector **and** are owned by the connection's owner. The emails say this is a
  "likely affected" list.

## Error-handling model

The monitors follow the same Try / Catch / Log pattern. The credential monitor logs a failed run
without the alert email:

```mermaid
flowchart TB
    T["Try scope"] -->|Succeeded| OK["Continue"]
    T -->|Failed / TimedOut| CA["Catch scope"]
    CA --> FF["Filter failed actions<br/>from result('Try')"]
    FF --> LG["Write Error row to PPMF | Logs<br/>(step, code, message, run link)"]
    LG --> AL["Alert admin recipients"]
    AL --> TR["Terminate: Failed"]

    classDef flow fill:#2563EB,stroke:#1E3FA8,color:#FFFFFF,stroke-width:2px
    classDef good fill:#107C10,stroke:#0A520A,color:#FFFFFF,stroke-width:2px
    classDef bad fill:#C2410C,stroke:#7C2D12,color:#FFFFFF,stroke-width:2px
    classDef table fill:#FFD166,stroke:#C98A00,color:#1D2124,stroke-width:2px
    classDef person fill:#BF0D3E,stroke:#8A0A2D,color:#FFFFFF,stroke-width:2px
    class T,FF flow
    class OK good
    class CA,TR bad
    class LG table
    class AL person
    linkStyle default stroke:#7A869A,stroke-width:2px
```

- **Per-environment isolation.** The environment loop has its own Try/Catch. One
  environment failing (permissions, region outage) logs an error and the scan continues.
- **Soft failures are warnings.** A failed app lookup, flow lookup or single owner email
  writes a Warning row; the rest of the run continues.
- **Bounded log fields.** Every value written to the Logs table is truncated to the column
  size (500 characters), so logging itself cannot fail on long error text.
- **Traceability.** Each log row carries the run ID, flow ID and a deep link to the run.

## Configuration app

```mermaid
flowchart LR
    U["Admin"] --> S["Configuration screen"]
    S -->|Save recipients<br/>validated emails| CFG[("Configuration")]
    S -->|Run inventory<br/>after confirmation| INV["Inventory Flow"]
    INV -->|status, message| S
    S -->|Enabled switch| ENV[("Environments")]
    U --> P["Service accounts, app registrations,<br/>subscriptions"]
    P -->|"validated, no duplicates"| TB[("PPMF tables")]
    S --> M["Monitoring flows"]
    M -->|"on / off"| WF[("Dataverse Processes table")]

    classDef person fill:#BF0D3E,stroke:#8A0A2D,color:#FFFFFF,stroke-width:2px
    classDef app fill:#002868,stroke:#5B8DEF,color:#FFFFFF,stroke-width:2px
    classDef flow fill:#2563EB,stroke:#1E3FA8,color:#FFFFFF,stroke-width:2px
    classDef table fill:#FFD166,stroke:#C98A00,color:#1D2124,stroke-width:2px
    class U person
    class S,P,M app
    class INV flow
    class CFG,ENV,TB,WF table
    linkStyle default stroke:#7A869A,stroke-width:2px
```

The app uses a single global theme record (`BrandTheme`, set in `App.OnStart`) in
Texas-flag colors. See [power-apps/theme](../power-apps/theme).

## Security model

- Flows run as the **flow owner's** connections (connection references). The owner needs
  Power Platform administrator rights to list connections and apps in every environment,
  and read access to each environment's Dataverse to resolve flows.
- Owners only receive their **own** connections; admins receive the full summary.
- No credentials, tokens or secrets are stored in PPMF tables. From Microsoft Graph, PPMF keeps
  only names, dates and status.
- The Monitoring flows page works with the signed-in user's own Dataverse permissions.
