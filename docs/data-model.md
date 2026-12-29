# Data model

All tables use the publisher prefix `ppmf_` and are user-owned.

```mermaid
erDiagram
    ppmf_config {
        string ppmf_name PK "Default"
        memo ppmf_adminemails "a@x.com;b@x.com"
        datetime ppmf_lastinventoryrun
        string ppmf_tenantid
        string ppmf_appclientid
    }
    ppmf_serviceaccount {
        string ppmf_name PK
        string ppmf_userprincipalname
        string ppmf_notifyemails "owners"
        int ppmf_passwordmaxagedays
        int ppmf_warningdays
        datetime ppmf_passwordexpireson
        bool ppmf_enabled
    }
    ppmf_appregistration {
        string ppmf_name PK
        string ppmf_clientid
        string ppmf_notifyemails "owners"
        int ppmf_warningdays
        datetime ppmf_nextexpiry
        bool ppmf_enabled
    }
    ppmf_subscription {
        string ppmf_solutionname PK
        string ppmf_solutionuniquename
        string ppmf_subscriberemail
        bool ppmf_enabled
    }
    ppmf_finding {
        string ppmf_title PK
        string ppmf_findingkey
        string ppmf_solutionname
    }
    ppmf_environments {
        string ppmf_displayname PK
        string ppmf_environmentname "environment GUID"
        string ppmf_environmenttype "Production, Sandbox, Developer, Default..."
        string ppmf_instanceurl "https://org.crm.dynamics.com/"
        bool ppmf_enabled "monitor this environment?"
        memo ppmf_solutionsjson "visible solutions"
    }
    ppmf_logs {
        string ppmf_ppmflogs1 PK "title"
        choice ppmf_loglevel
        choice ppmf_sourcetype
        string ppmf_environmentname
        string ppmf_componentname
        string ppmf_componentid
        string ppmf_executionid
        string ppmf_correlationid
        string ppmf_location "step that failed"
        string ppmf_errorcode
        memo ppmf_summarymessage
        memo ppmf_technicaldetailsjson
        string ppmf_deeplinkurl
        datetime ppmf_occurredon
        string ppmf_solutionname
        string ppmf_affectedrecordid
    }
    ppmf_emailtemplates {
        string ppmf_name PK
        string ppmf_subject
        memo ppmf_body
    }
    ppmf_environments ||..o{ ppmf_logs : "environment name"
```

## PPMF | Configuration (`ppmf_config`)

One row, named `Default`. New settings are added as new columns.

| Column | Logical name | Type | Notes |
|---|---|---|---|
| Name | `ppmf_name` | Text (100) | Primary column. Always `Default`. |
| Admin Emails | `ppmf_adminemails` | Multiline text (4,000) | Semicolon-separated recipients for summaries and failure alerts |
| Last Inventory Run | `ppmf_lastinventoryrun` | Date and time | Set by the configuration app |
| Tenant ID | `ppmf_tenantid` | Text (100) | Directory ID recorded on the Microsoft Graph connection page |
| App Client ID | `ppmf_appclientid` | Text (100) | Client ID recorded on the same page. Never a secret |

## PPMF | Environments (`ppmf_environments`)

| Column | Logical name | Type | Notes |
|---|---|---|---|
| Display Name | `ppmf_displayname` | Text | Primary column |
| Environment Name | `ppmf_environmentname` | Text | Environment ID (GUID, or `Default-<tenant>`) |
| Environment Type | `ppmf_environmenttype` | Text | Production, Sandbox, Developer, Default, Trial |
| Instance Url | `ppmf_instanceurl` | Text | Dataverse URL; needed to resolve flows |
| Enabled | `ppmf_enabled` | Yes/No | Monitors skip environments set to No. The inventory adds new environments as **No** |
| Solutions JSON | `ppmf_solutionsjson` | Multiline text | Visible solutions, refreshed by every inventory |

## PPMF | Service Account (`ppmf_serviceaccount`)

| Column | Logical name | Type | Notes |
|---|---|---|---|
| Account Name | `ppmf_name` | Text (200) | Primary column |
| User Principal Name | `ppmf_userprincipalname` | Text (320) | Sign-in name |
| Purpose | `ppmf_purpose` | Text (1,000) | |
| Notify Emails | `ppmf_notifyemails` | Text (1,000) | Owners, separated by semicolons |
| Password Max Age (Days) | `ppmf_passwordmaxagedays` | Whole number (1 to 3,650) | Blank uses the domain policy |
| Warning Days | `ppmf_warningdays` | Whole number (1 to 365) | Blank means 14 |
| Enabled | `ppmf_enabled` | Yes/No | Only enabled accounts are checked |
| Last Password Change, Password Expires On, Last Check Status, Last Checked On | `ppmf_lastpasswordchange`, `ppmf_passwordexpireson`, `ppmf_lastcheckstatus`, `ppmf_lastcheckedon` | | Set by the monitor |

## PPMF | App Registration (`ppmf_appregistration`)

| Column | Logical name | Type | Notes |
|---|---|---|---|
| App Name | `ppmf_name` | Text (200) | Primary column |
| Client ID | `ppmf_clientid` | Text (50) | Application (client) ID |
| Purpose | `ppmf_purpose` | Text (200) | |
| Notify Emails | `ppmf_notifyemails` | Text (1,000) | Owners, separated by semicolons |
| Warning Days | `ppmf_warningdays` | Whole number (0 to 365) | Blank means 14 |
| Enabled | `ppmf_enabled` | Yes/No | Only enabled rows are checked |
| Next Credential, Next Expiry, Last Check Status, Last Checked On | `ppmf_nextcredential`, `ppmf_nextexpiry`, `ppmf_lastcheckstatus`, `ppmf_lastcheckedon` | | Set by the monitor. Never holds a secret value |

## PPMF | Subscription (`ppmf_subscription`)

One row per person per solution. Saved by the app; no flow sends subscriber alerts yet.

| Column | Logical name | Notes |
|---|---|---|
| Solution Name | `ppmf_solutionname` | Primary column |
| Solution Unique Name | `ppmf_solutionuniquename` | Key for matching alerts; survives renames |
| Solution ID | `ppmf_solutionid` | |
| Subscriber Email | `ppmf_subscriberemail` | |
| Environment Name / ID | `ppmf_environmentname`, `ppmf_environmentid` | One environment, or all |
| Component Types, Minimum Severity, Frequency | `ppmf_componenttypes`, `ppmf_minimumseverity`, `ppmf_frequency` | What to alert on, and how often |
| Enabled, Source, Last Alert On | `ppmf_enabled`, `ppmf_source`, `ppmf_lastalerton` | |

## PPMF | Finding (`ppmf_finding`)

Reserved. It will hold one row per problem, with its solution, severity, impact score, owner,
first and last seen dates and number of occurrences. No flow writes to it in 1.1.

## PPMF | Logs (`ppmf_logs`)

All text columns hold up to 500 characters; flows truncate values to fit.

| Column | Logical name | Notes |
|---|---|---|
| Title | `ppmf_ppmflogs1` | e.g. `Detect Broken Connections - environment failed` |
| Log Level | `ppmf_loglevel` | Info, Warning, Error, Critical, Audit |
| Source Type | `ppmf_sourcetype` | Canvas App, Model-Driven App, Cloud Flow, Dataflow, Custom API, Solution |
| Summary Message | `ppmf_summarymessage` | Human-readable summary |
| Technical Details | `ppmf_technicaldetailsjson` | Failed-action JSON or findings (truncated) |
| Location | `ppmf_location` | Action or scope where it happened |
| Error Code | `ppmf_errorcode` | Connector or PPMF error code |
| Environment Name | `ppmf_environmentname` | Environment display name, or `All` |
| Component Name / ID | `ppmf_componentname`, `ppmf_componentid` | Flow display name and ID |
| Execution ID | `ppmf_executionid` | Flow run ID |
| Correlation ID | `ppmf_correlationid` | Client tracking ID |
| Deep Link URL | `ppmf_deeplinkurl` | Link to the flow run |
| Occurred On | `ppmf_occurredon` | UTC timestamp |
| Solution Name | `ppmf_solutionname` | `Power Platform Monitoring Framework` |

### Choice values

| Log Level | Value | | Source Type | Value |
|---|---|---|---|---|
| Info | 426170000 | | Canvas App | 426170000 |
| Warning | 426170001 | | Model-Driven App | 426170001 |
| Error | 426170002 | | Cloud Flow | 426170002 |
| Critical | 426170003 | | Dataflow | 426170003 |
| Audit | 426170004 | | Custom API | 426170004 |
| | | | Solution | 426170005 |

## PPMF | Email Templates (`ppmf_emailtemplates`)

| Column | Logical name | Type |
|---|---|---|
| Name | `ppmf_name` | Text |
| Subject | `ppmf_subject` | Text |
| Body | `ppmf_body` | Multiline text |

Optional. See [Email content](configuration.md#email-content) for the names and placeholders.
