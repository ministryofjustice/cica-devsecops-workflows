# Dependency and container hygiene

This guide covers the shared approach to dependency updates and container
images. The configuration and Dockerfile in
[cica-apply-web](https://github.com/ministryofjustice/cica-apply-web) are an
application example, not defaults imposed by these reusable workflows. Check
the relevant branch of that repository before applying its settings elsewhere.

## Dependabot updates

Put `.github/dependabot.yml` on the repository's default branch. Dependabot
checks for version updates when the configuration is added or changed, then
follows its schedule. Grouping updates reduces review noise; choose groups
that reflect how the repository reviews and tests changes.

- In this workflow repository, the
  [Dependabot configuration](../.github/dependabot.yml) groups GitHub Actions
  updates into major and patch/minor PRs. It checks workflow files under
  `.github/workflows`; `directory: '/'` does not cover nested composite action
  files. Tool versions stored as plain strings still need separate maintenance.
- The cica-apply-web example groups npm updates by production/development
  dependency and major/patch/minor version. Docker and GitHub Actions each
  have a separate group. It checks weekly and deliberately ignores Node base
  image major updates; review that constraint when planning a Node upgrade.

Review major upgrades and coordinate related packages when they must move
together. Patch and minor updates can also break behavior. Development
dependencies can affect build output, so they are not necessarily without
production risk. Groups apply to version updates by default; security-update
grouping must be configured separately. Do not rely on a fixed number of PRs:
unmatched updates and security updates can arrive separately.

### Auto-merge and CI

Grouping does not enable auto-merge. Before enabling it, ensure the relevant
tests and security checks are required and actually block merging, and review
the risks of the dependencies in each group. Dependabot PRs have different
token and secret access from ordinary PRs; verify that required checks run
successfully with the configured Dependabot secrets.

The current [container workflow](../.github/workflows/reusable-container.yml)
starts a container but only logs `docker ps`; it does **not** assert that the
application is running or serving requests. Do not rely on that smoke test to
auto-merge base-image updates.

## Container images

For Node services such as [cica-apply-web](https://github.com/ministryofjustice/cica-apply-web/blob/master/Dockerfile):

- Use a multi-stage build: install and build with development dependencies,
  prune them, and copy the runtime application into a separate image.
- Pin the base image by digest. The application example uses a global
  `ARG` as the single source for its build and runtime stages. Check that
  Dependabot updates the pin and that the container scan identifies the base
  image after changing the Dockerfile.
- The reusable container workflow defaults to the `production` build target.
  Name the runtime stage `production` or set the `build-target` input explicitly.
- Limit the build context and runtime contents, exclude secrets, and run as a
  non-root user. A `.dockerignore` allow-list limits the build context, but
  does not prevent build-generated or allowed files being copied into the
  runtime image; review what each `COPY` includes.
- Where the application supports it, start Node directly and remove npm from
  the runtime image. Check that this preserves the existing startup behavior
  and that the application handles shutdown signals.

See the application repository's `Dockerfile` and `.dockerignore` for its
specific implementation, and [workflow inputs](inputs.md) for container options.

## Security triage

Regular version updates reduce exposure but do not replace alert monitoring:
do not wait for the weekly schedule to address an urgent finding. The targets
used by this guide are Critical dependency findings within 72 hours, High
dependency findings within 7 days, and Critical/High code findings within 14
days. Investigate exposed secrets immediately and rotate or remove them; do
not silence them with a Snyk ignore.

Fix findings where possible. Use a `.snyk` ignore only when no upgrade or patch
is available; use `exclude:` rather than `ignore:` for Snyk Code findings.
Hand-review exceptions, record a reason and expiry, and remove them when no
longer needed. For dependency ignores, the expiry should be no longer than the
matching SLA. The
[policy reconciliation action](../actions/snyk-policy-reconcile/action.yml)
reports stale, active and new findings for triage; it does not edit the policy.
