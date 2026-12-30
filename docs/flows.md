# Flows

## PPMF | Connections | Detect Broken Connections

| | |
|---|---|
| **Trigger** | Recurrence, daily |
| **Connectors** | Microsoft Dataverse, Power Apps for Admins, Office 365 Outlook |
| **Reads** | `ppmf_config`, `ppmf_environments` (Enabled = Yes), each environment's `workflows` and `connectionreferences` |
| **Writes** | `ppmf_logs`; emails to owners and admins |

### Logic

```mermaid
flowchart TB
    A["Initialize variables<br/>findings, counters, run URL"] --> B["Get Configuration<br/>(admin emails)"]
    B --> C["List Environments<br/>Enabled = Yes"]
    C --> D{"For each environment"}
    D --> E["Get Connections as Admin"]
    E --> F["Filter: status ≠ Connected"]
    F --> G{"Any broken?"}
    G -- No --> D
    G -- Yes --> H["Get Apps as Admin"]
    H --> I{"For each broken connection"}
    I --> J["Compose connection details<br/>owner, connector, error"]
    J --> K["Apps: same connector + same owner"]
    K --> L{"Instance URL known?"}
    L -- Yes --> M["Connection references for this connection"]
    M --> N["Flows whose clientdata contains<br/>the connection or a reference"]
    L -- No --> O["Flows: not checked"]
    N --> P["Append finding"]
    O --> P
    P --> I
    D -->|done| Q{"Any findings?"}
    Q -- Yes --> R["Admin summary email"]
    R --> S["One email per owner"]
    S --> T["Log Warning + findings"]
    Q -- No --> U["Log Info: no issues"]

    classDef table fill:#FFD166,stroke:#C98A00,color:#1D2124,stroke-width:2px
    classDef service fill:#6D3FC0,stroke:#4A2A86,color:#FFFFFF,stroke-width:2px
    classDef flow fill:#2563EB,stroke:#1E3FA8,color:#FFFFFF,stroke-width:2px
    classDef choice fill:#0F766E,stroke:#0A4F4A,color:#FFFFFF,stroke-width:2px
    classDef person fill:#BF0D3E,stroke:#8A0A2D,color:#FFFFFF,stroke-width:2px
    class B,C,T,U table
    class E,H,M service
    class A,F,J,K,N,O,P flow
    class D,G,I,L,Q choice
    class R,S person
    linkStyle default stroke:#7A869A,stroke-width:2px
```

### What counts as "broken"

A connection is reported when its first status entry is anything other than `Connected`
(for example `Error` with codes such as `Unauthenticated`, `ConnectionAuthorizationFailed`
or `ConnectionNotFound`). Connections with no status entry are ignored.

### Error handling

| Failure | Result |
|---|---|
| A whole environment can't be scanned | Error row logged; scan continues; admin summary reports the count |
| App lookup fails | Warning row; findings show "App lookup failed - see Logs" |
| Flow lookup fails | Warning row; findings show "Flow lookup failed - see Logs" |
| One owner email fails | Warning row; other owners still notified |
| Anything else fails | Catch scope: Error row, failure alert to admins, run ends as Failed |

## PPMF | Inventory Flow

| | |
|---|---|
| **Trigger** | Power Apps (V2), called by the configuration app, Daily Refresh and Setup |
| **Connectors** | Power Platform for Admins V2, Microsoft Dataverse |
| **Returns** | `status` (`Succeeded`/`Failed`) and `message` to the app |

```mermaid
flowchart LR
    A["List environments<br/>for this user"] --> B{"For each"}
    B --> C["Find row by environment ID"]
    C --> D{"Exists?"}
    D -- Yes --> E["Update name, type, solutions<br/>(Enabled unchanged)"]
    D -- No --> F["Create row<br/>Enabled = No"]
    E --> B
    F --> B
    B -->|done| G["Respond: Succeeded"]
    B -.->|failure| H["Log Error → Respond: Failed → Terminate"]

    classDef service fill:#6D3FC0,stroke:#4A2A86,color:#FFFFFF,stroke-width:2px
    classDef choice fill:#0F766E,stroke:#0A4F4A,color:#FFFFFF,stroke-width:2px
    classDef flow fill:#2563EB,stroke:#1E3FA8,color:#FFFFFF,stroke-width:2px
    classDef table fill:#FFD166,stroke:#C98A00,color:#1D2124,stroke-width:2px
    classDef good fill:#107C10,stroke:#0A520A,color:#FFFFFF,stroke-width:2px
    classDef bad fill:#C2410C,stroke:#7C2D12,color:#FFFFFF,stroke-width:2px
    class A service
    class B,D choice
    class C flow
    class E,F table
    class G good
    class H bad
    linkStyle default stroke:#7A869A,stroke-width:2px
```

It also stores each environment's visible solutions, which the Subscriptions page lists.

## PPMF | Inventory | Daily Refresh

Runs the Inventory Flow every day at 08:00 UTC. It ships **off**.

## PPMF | Flows | Monitor Production Failures

| | |
|---|---|
| **Trigger** | Recurrence, daily |
| **Reads** | Environments with Enabled = Yes; each environment's `flowrun` table |
| **Finds** | Runs with status `Failed` in the last 24 hours (`varLookbackHours`) |
| **Notifies** | Admins (all failures) and each flow owner (their own) |

It covers every enabled environment, whatever its type, so enable only the ones that matter.
It relies on cloud flow run history in Dataverse, which holds runs of solution flows.

## PPMF | App Registrations | Monitor Credential Expiration

| | |
|---|---|
| **Trigger** | Recurrence, daily |
| **Reads** | **PPMF \| App Registration** rows with Enabled = Yes; Microsoft Graph `applications` |
| **Finds** | The current secret or certificate with the latest end date, when it ends within the warning days |
| **Notifies** | Admins and the row's owner emails |

Alerts stop once a newer credential exists. If every credential has already expired, the row's
status says so, but no email is sent. Only names and dates are read, never secret values.

## PPMF | Service Accounts | Monitor Password Expiration

| | |
|---|---|
| **Trigger** | Recurrence, daily |
| **Reads** | **PPMF \| Service Account** rows with Enabled = Yes; Microsoft Graph `users` and `domains` |
| **Finds** | Passwords that have expired or will expire within the warning days |
| **Notifies** | Admins and the row's owner emails |

The expiry date is the last password change plus the row's max age, or the domain's password
policy when the max age is blank. Accounts whose passwords never expire are marked
`Never expires`.

## PPMF | Solutions | Monitor Deletion Events

| | |
|---|---|
| **Trigger** | Recurrence, hourly |
| **Reads** | Environments with Enabled = Yes; each environment's solution history |
| **Finds** | Solutions deleted in the previous hour |
| **Notifies** | Admins |

## PPMF | Setup | Initialize Framework

Optional. Creates the `Default` configuration row if it is missing, runs the inventory, and
reports which email templates are missing. The configuration app creates the same row the first
time it opens, so you don't need this flow to get started.

## When one item fails

In every monitor, one environment, account or app registration that can't be checked is logged as
an Error and the run continues. A failed account or app registration also shows its error in the
app. These item failures don't trigger an email of their own yet.
