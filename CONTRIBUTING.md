# Contributing to PPMF

Thanks for helping improve PPMF.

## Report a problem or idea
Open an [issue](https://github.com/manjugundala/PPMF/issues) with:
- what you expected and what happened,
- the relevant **PPMF | Logs** rows (remove names and email addresses), and
- your solution version.

## Change the solution
1. Download `PPMF_<version>_unmanaged.zip` from [`solution/`](solution/) and import it into a **development** environment.
2. Make your changes inside the **Power Platform Monitoring Framework** solution.
3. Follow the existing patterns:
   - Try/Catch scopes with logging to **PPMF | Logs**; truncate log values to 500 characters.
   - Read settings from **PPMF | Configuration**; respect **Environments → Enabled**.
   - Use `BrandTheme` colors in apps.
4. Run **Solution checker** and fix any critical or high findings.
5. Update the source in `src/`, `CHANGELOG.md` and the docs, then open a pull request.
   Attach the exported unmanaged zip to the pull request. Maintainers update `solution/`.

## Release checklist (maintainers)
1. Set the solution version and the version label in the app to the same number.
2. Publish the app, then export **managed and unmanaged** at that version.
3. Check both zips for email addresses, tenant IDs and secrets.
4. Replace the zips and `SHA256SUMS.txt` in `solution/`, and update `CHANGELOG.md`, `CITATION.cff`,
   the README badges and `src/`.
5. Create a release tagged `v<solution version>` with both zips and `SHA256SUMS.txt`.

## Code of conduct
Be respectful and constructive.
