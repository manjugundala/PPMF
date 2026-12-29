# Changelog

All notable changes to PPMF are documented here.
This project follows [Semantic Versioning](https://semver.org/) for solution versions.

## [1.1.0.0] - 2026-12-29

### Added
- **Monitor Credential Expiration**: daily check of app registration secrets and certificates.
- **Monitor Password Expiration**: daily check of service account passwords.
- **Monitor Production Failures**: daily report of failed cloud flow runs in the last 24 hours.
- **Monitor Deletion Events**: hourly alert when a solution is deleted.
- **Inventory | Daily Refresh**: optional daily inventory. Ships turned off.
- **Setup | Initialize Framework** now creates the configuration row, refreshes the inventory
  and reports missing email templates.
- **PPMF - Configuration App**: dashboard with setup checklist, and pages for service accounts,
  app registrations, solution subscriptions, monitoring flows (on/off) and the Microsoft Graph connection.
- Owner emails on service accounts and app registrations: required, several allowed, separated by semicolons.
- Tables: **Service Account**, **App Registration**, **Subscription** and **Finding**.
- **Environments → Solutions JSON**, filled by the inventory for the subscription picker.
- **Configuration → App Client ID** and **Tenant ID**.
- Email templates: four monitors use a matching row in **PPMF | Email Templates** and fall back
  to built-in text.
- Readable source in `src/`.

### Changed
- **New environments are added with monitoring off.** Existing choices are kept.
- The app blocks duplicate service accounts, app registrations, subscriptions and owner emails,
  and removes repeated alert recipients.
- `Application Users | Monitor Credential Expiration` is now `App Registrations | Monitor Credential Expiration`.

### Removed
- **Logger Flow**, which created empty rows. Flows log directly.
- An unused Office 365 Outlook connection reference left over from another solution.

### Known issues
- Subscriptions are saved, but no alerts are sent to subscribers yet.
- When an account or app registration can't be checked, the error is logged and shown in the app,
  but no email is sent.
- The inventory sets **Instance Url** only when it first adds an environment. See
  [Troubleshooting](docs/troubleshooting.md).

## [1.0.1.0] - 2026-11-24

### Fixed
- Added the **Power Platform for Admins V2** connection reference (used by Inventory Flow)
  to the solution, so it imports into new environments without a missing-dependency error.

## [1.0.0.0] - 2026-11-24

### Added
- **Detect Broken Connections** flow: daily scan of enabled environments for broken
  connections, with exact flow-impact mapping (direct connections and connection
  references), likely app impact, per-owner emails with fix links, admin summary,
  and structured logging.
- **Inventory Flow** returns status to the app, creates new environments as Enabled,
  preserves existing Enabled choices, and logs failures.
- **PPMF | Configuration** table (admin emails, last inventory run).
- **PPMF - Configuration App**: alert recipients with validation, inventory with
  confirmation, per-environment monitoring switches, search.
- **BrandTheme** (Texas-flag colors) for Power Apps, and brand icons.

### Changed
- **PPMF | Environments → Enabled** now defaults to Yes.
- **PPMF | Logs** text columns sized to 500 characters; all flow log writes are truncated to fit.

### Known issues
- **Logger Flow** creates empty rows (inputs not mapped). Flows log directly instead.
- Roadmap monitors ship as placeholders.
