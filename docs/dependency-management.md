# Dependency Management

This guide covers the current CICA dev team approach to dependency updates. The [configuration](https://github.com/ministryofjustice/cica-apply-web/blob/master/.github/dependabot.yml)
 in [cica-apply-web](https://github.com/ministryofjustice/cica-apply-web) is an
application example, not defaults imposed by these reusable workflows. Check
the relevant branch of that repository before applying its settings elsewhere.

Familiarise yourself with the Ministry of Justice Developer portal [Dependabot guidelines](https://developer-portal.service.justice.gov.uk/guidelines/dependabot-guidelines.html).

## Dependabot updates

Put `.github/dependabot.yml` on the repository's default branch. Dependabot
checks for version updates when the configuration is added or changed, then
follows its schedule. Grouping updates reduces review noise; choose groups
that reflect how the repository reviews and tests changes.

- In this workflow repository, the
  [Dependabot configuration](../.github/dependabot.yml) checks GitHub Actions
  daily and leaves updates for individual review. It checks workflow files
  under `.github/workflows`; `directory: '/'` does not cover nested composite
  action files. Tool versions stored as plain strings still need separate
  maintenance.
- The cica-apply-web example checks daily, grouping production and development
  dependency patch and minor updates separately to help manage the backlog and
  manual releases. Major, Docker and GitHub Actions updates remain individual.
  Review group sizes and test each group before release; split groups if they
  become difficult to review or troubleshoot.

Review major upgrades and coordinate related packages when they must move
together. Patch and minor updates can also break behavior. Development
dependencies can affect build output, so they are not necessarily without
production risk.

Groups in `.github/dependabot.yml` apply to version updates by default; they
do not automatically group security updates. To group security updates, add a
group with `applies-to: security-updates` under the relevant `updates` entry.
For example, an npm entry can define separate groups for the two update types:

```yaml
updates:
  - package-ecosystem: npm
    directory: /
    schedule:
      interval: daily
    groups:
      npm-version-updates:
        applies-to: version-updates
        patterns:
          - "*"
      npm-security-updates:
        applies-to: security-updates
        patterns:
          - "*"
```

Security updates must also be enabled in the repository or organization
settings; defining a group does not enable them. Configure the security group
for each package-ecosystem entry that needs it, and choose its patterns and
other matching rules deliberately. Do not rely on a fixed number of PRs:
unmatched updates and security updates can arrive separately.

## Security triage

Regular version updates reduce exposure but do not replace alert monitoring:
do not wait for the weekly schedule to address an urgent finding. The targets
The targets used by this guide are Critical dependency findings within 48 hours where possible, High
dependency findings within 7 days, and Critical/High code findings within 14
days. Investigate exposed secrets immediately and rotate or remove them; do
not silence them with a Snyk ignore.

Fix findings where possible. Use a `.snyk` ignore only when no upgrade or patch
is available; use `exclude:` rather than `ignore:` for Snyk Code findings.
Hand-review exceptions, record a reason and expiry, and remove them when no
longer needed. For dependency ignores, the expiry should be no longer than the
matching SLA.
