# Configuration

All settings are managed in **PPMF - Configuration App**, a canvas app for system
administrators. Settings are stored as data in the **PPMF | Configuration** table, so they
survive solution upgrades.

![Configuration app](images/configuration-app.png)

## Alert recipients

Administrators who receive the daily summary and failure alerts.

1. Enter one or more email addresses, separated by semicolons (`;`).
2. Any invalid address is shown in red under the box and **Save** stays disabled.
3. Click **Save recipients**. Addresses are trimmed, lowercased and stored as
   `a@contoso.com;b@contoso.com` in `ppmf_adminemails`. Repeated addresses are saved once.

The monitoring flows read this value at the start of every run. No flow changes are needed.

## Environment inventory

**Run inventory now** starts `PPMF | Inventory Flow`, which:

- lists every environment the flow owner can access,
- **adds** environments that aren't in the table yet, with monitoring **off**,
- **updates** the name, type and solution list of existing environments, and
- **never changes** an existing environment's Enabled/Disabled choice.

You'll be asked to confirm first, because the inventory lists **all** environments.
When it finishes, the app shows the result and updates **Last run**.

Run the inventory whenever environments or solutions change, or turn on **Inventory: Daily
Refresh** on the Monitoring flows page. Deleted environments stay in the list; switch them off.

## Choosing which environments are monitored

The **Monitored environments** list shows every environment with a switch:

| Switch | Effect |
|---|---|
| **Enabled** | Included in the connection, flow failure and solution deletion monitors |
| **Disabled** | Skipped by those monitors; it stays in the list so the choice is remembered |

Typical choices: disable personal developer environments and trial environments;
keep production and shared environments enabled.

Use the search box to filter by name or environment ID.

## Service accounts

![Service accounts page](images/service-accounts.png)

Add the accounts whose passwords PPMF should watch.

| Field | Notes |
|---|---|
| Account name, User principal name | Required. The same account can't be added twice |
| Password max age (days) | 1 to 3,650. Leave blank to use the domain's password policy |
| Warn before (days) | 1 to 365. Blank means 14 |
| Owner emails | Required. Separate several with semicolons. Admins are always notified too |
| Monitor this account | Off means the account is skipped |

## App registrations

![Add app registration form](images/app-registrations.png)

Add the Microsoft Entra app registrations whose client secrets and certificates PPMF should
watch. Enter the application (client) ID and at least one owner email. The same client ID can't
be added twice. PPMF reads expiry dates only. **Never enter a secret value in PPMF.**

## Subscriptions (preview)

![Add subscription form](images/subscriptions.png)

Choose a solution and the people who should hear about failures in it. Solutions come from the
last inventory, and each person is saved as a separate subscription.

> Subscriptions are saved, but PPMF doesn't send alerts to subscribers yet. See the
> [roadmap](roadmap.md).

## Monitoring flows

**Configuration → Monitoring flows** turns each PPMF monitor on or off. The switch changes the
real state of the cloud flow, right away.

![Monitoring flows page](images/monitoring-flows.png)

You need permission to change the flows in Dataverse.

## Microsoft Graph connection

**Configuration → Microsoft Graph connection** records the tenant ID and client ID of the app
registration used for Microsoft Graph, for reference and for the setup checklist. In version 1.1
the flows sign in with the **HTTP with Microsoft Entra ID (preauthorized)** connection, not with
these values.

## Schedules

| Flow | Default schedule |
|---|---|
| Detect Broken Connections | Daily at 16:00 UTC |
| Monitor Production Failures | Daily at 16:00 UTC |
| Monitor Credential Expiration | Daily at 16:00 UTC |
| Monitor Password Expiration | Daily at 16:00 UTC |
| Monitor Deletion Events | Every hour |
| Inventory: Daily Refresh | Daily at 08:00 UTC (ships off) |

To change a schedule, edit the flow's **Recurrence** trigger.

## Email content

Admins get a summary from every monitor. Owners get only what is theirs. Solution deletion
alerts go to admins only.

Broken connection emails have built-in text. The other monitors look for a row with this name in
**PPMF | Email Templates** and use built-in text if there isn't one:

| Name | Used by | Placeholders |
|---|---|---|
| `FlowFailures` | Monitor Production Failures | `{{Count}}`, `{{LookbackHours}}`, `{{Audience}}`, `{{Table}}`, `{{RunUrl}}` |
| `ServiceAccountPasswordExpiring` | Monitor Password Expiration | `{{Count}}`, `{{Table}}`, `{{RunUrl}}` |
| `AppSecretExpiring` | Monitor Credential Expiration (admin email) | `{{Count}}`, `{{Table}}`, `{{RunUrl}}` |
| `SolutionDeletion` | Monitor Deletion Events | `{{Count}}`, `{{WindowStart}}`, `{{WindowEnd}}`, `{{Table}}`, `{{RunUrl}}` |

## Theme

The app's look comes from a single record, `BrandTheme`, set in `App.OnStart`.
To restyle the app, edit the colors there. See [power-apps/theme](../power-apps/theme).
