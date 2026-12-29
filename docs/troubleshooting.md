# Troubleshooting

## No emails arrive

1. Open **PPMF | Logs** and look for `owner notification failed` or `run failed`.
2. Check the **Office 365 Outlook** connection used by the solution. If it shows
   *"Unauthorized"* or *"connection isn't working"*, open **Connections**, choose
   **Fix connection**, and sign in again.
3. Confirm at least one valid address is saved in the configuration app.

## The scan finds nothing / checks no environments

The scan only covers environments with **Enabled = Yes**, and new environments start off.
Turn them on in the configuration app. Also check that the flow itself is on, under
**Configuration → Monitoring flows**.

## "Flows: Not checked - Instance URL missing"

The environment row has no Dataverse URL (for example, an environment without Dataverse).
If it does have Dataverse, fill in **Instance Url** on its row in **PPMF | Environments**:
the inventory sets the URL only when it first adds an environment. Environments without
a URL are also skipped by the flow failure and solution deletion monitors.

## A service account or app registration shows an error or "Not checked"

- **Not checked:** the monitor hasn't run since the row was added, or monitoring is off for it.
- **An error:** check the sign-in name or client ID, then the `check failed` row in **PPMF | Logs**.
- **Every row fails:** the **HTTP with Microsoft Entra ID (preauthorized)** connection is broken,
  or its account can't read users, domains or app registrations.

## A solution is missing from the subscription list

Run the inventory again. The list shows the visible solutions found by the last run.

## A switch on the Monitoring flows page goes back

You don't have permission to change that flow. Ask its owner to share it with you as a co-owner,
or ask an administrator for the right security role.

## Log rows fail to save

Text columns in **PPMF | Logs** are limited to 500 characters. The shipped flows truncate
values. If you add your own logging, wrap values in `take(string(...), 500)`.

## The configuration app shows black boxes and no text (published app only)

This happens when the theme is defined as a **named formula** record in `App.Formulas`:
Studio shows the colors, but the published player can return blank values, which renders
as black. PPMF sets the theme in `App.OnStart` instead:

```powerfx
Set(BrandTheme, { Primary: RGBA(0, 40, 104, 1), /* ... */ })
```

If you change the theme, keep it in `App.OnStart`, choose **Run OnStart** in Studio, then
save and publish.

## "Run inventory" shows "Inventory failed"

Check the newest `Inventory Flow - run failed` row in the logs. The usual causes are an
expired **Power Platform for Admins V2** connection or the account lacking admin rights.

## Admin connectors return 403 / Forbidden

The connection owner needs the Power Platform administrator (or Dynamics 365
administrator) role. See [Permissions](installation.md#permissions).
