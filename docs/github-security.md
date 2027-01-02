# GitHub security configuration

This document explains the repository's GitHub-native security integration and
the administrative actions that cannot be performed by committing files. The
repository is a public, Haskell-only Cabal package with a small C shim and two
static C test fixtures; its only external GitHub Actions dependencies are
pinned to full commit SHAs.

Do not change repository settings, publish advisories, request CVE identifiers,
or rotate credentials from this document without explicit maintainer
authorization. The commands below are written for `daviduhden/haskell-openbsd`.

## Files configured in the repository

| File | Purpose |
| --- | --- |
| [`.github/SECURITY.md`](../.github/SECURITY.md) | Supported versions, scope, private reporting, coordinated disclosure, dependency policy |
| [`.github/VULNERABILITY_REPORT.yml`](../.github/VULNERABILITY_REPORT.yml) | Structured form shown by GitHub Private Vulnerability Reporting |
| [`.github/ISSUE_TEMPLATE/config.yml`](../.github/ISSUE_TEMPLATE/config.yml) | Links to private reporting from the issue chooser; blank issues remain enabled |
| [`.github/ISSUE_TEMPLATE/bug_report.yml`](../.github/ISSUE_TEMPLATE/bug_report.yml) | Ordinary bug reports with a warning not to disclose vulnerabilities publicly |
| [`.github/dependabot.yml`](../.github/dependabot.yml) | Weekly Dependabot version updates for GitHub Actions in `.github/workflows` |
| [`.github/workflows/dependency-review.yml`](../.github/workflows/dependency-review.yml) | Pull-request dependency review with license checks disabled |
| [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) | Manual OpenBSD 8.0 VM build, test, sdist, and privileged root tests |
| [`.github/workflows/agent-knowledge-validation.yml`](../.github/workflows/agent-knowledge-validation.yml) | Manual agent knowledge validation workflow |

The local YAML files are validated with `yamllint --strict .`, `actionlint`,
and `zizmor --persona pedantic .` (see the README and AGENTS.md). They do not
prove that GitHub has accepted or run a remote setting.

## Dependency and analysis coverage

| Area | Coverage in this repository |
| --- | --- |
| Dependabot alerts | Enabled; generates alerts for dependencies detected by the dependency graph. Cabal/Haskell is not a GitHub-supported ecosystem, so the Haskell dependencies do not appear. |
| Dependabot security updates | Enabled; limited to dependencies visible to the dependency graph. Actions pinned to SHAs do not generate Dependabot alerts, although Dependabot version updates still update SHA pins and their trailing version comments. |
| Dependabot version updates | Configured by `.github/dependabot.yml` for the `github-actions` ecosystem only; minor/patch and major updates are grouped separately, with a 7-day cooldown for version updates. |
| Dependency graph | Active. The exported SBOM contains the GitHub Actions references only; it is not an authoritative Cabal dependency inventory. |
| Dependency Review | Configured for pull requests to `main`. `license-check` is disabled because the project has no automated third-party license policy. High-or-higher vulnerabilities in runtime, development, or unknown scopes fail the check. |
| CodeQL / Code Scanning | Default setup is configured for `actions` and `c-cpp` with the default query suite and weekly schedule. Do not add `.github/workflows/codeql.yml` while default setup is active; default and advanced setup must not be enabled simultaneously. CodeQL has no Haskell support. |
| Static analysis for Haskell | No CodeQL language exists. GHC warnings are enabled in `openbsd.cabal`; HLint was evaluated but not added because it is a style linter rather than a security analyzer and its wrapper action uses a mutable container tag and needs write access to code scanning. |
| Secret scanning | Enabled for partner/provider patterns. Non-provider/generic patterns and validity checks are currently disabled and require repository-admin activation. |
| Push protection | Enabled for provider patterns. Generic-pattern push protection also requires non-provider patterns to be enabled. |
| Private vulnerability reporting | Enabled; custom reporting form is `.github/VULNERABILITY_REPORT.yml`. |
| Artifact attestations / SBOM / OIDC | Not configured. The repository has no GitHub Releases, tagged release artifacts, or cloud deployment workflow, so there is no release artifact to attest; generating an incomplete Cabal SBOM would be misleading. |
| Rulesets / branch protection | No active rulesets or classic branch protection currently apply to `main`. Actionable settings are listed below. |

## Maintainer procedure for private vulnerability reports

1. Triage the report in **Security and quality -> Advisories** or the private
   vulnerability report conversation. Do not copy vulnerability details into
   public issues, pull requests, commit messages, CI logs, or documentation.
2. Confirm the affected package versions against `openbsd.cabal` and test the
   issue in a disposable OpenBSD 8.0 VM. Check both the default build and the
   `openbsd80` build. Record the architecture used for each result
   and whether the optional arm64 job ran.
3. Create or use the draft repository security advisory. Add the reporter as a
   collaborator when collaboration is needed. Keep severity, CWE, and
   affected-product information in the advisory rather than public channels.
4. Prepare the fix in the advisory's temporary private fork. Keep secrets and
   non-OpenBSD build workarounds out of commits. Add or update tests in
   `test/Spec.hs` when the vulnerability is reproducible, and run the CI
   workflow on the disposable OpenBSD VM. Do not run privileged or pledge tests
   on a workstation.
5. Decide the package version change under the package versioning policy in
   `openbsd.cabal`. The repository has no `CHANGELOG.md`; keep the advisory's
   affected/fixed versions consistent with the released `openbsd.cabal`
   version. If a changelog is introduced, update it in the same release work.
6. Before publication, add the fixed version to the advisory whenever a fixed
   release is available. Publishing without a fix version leaves Dependabot
   users without an upgrade target. Edit the advisory after publication if a
   correction is needed; the advisory URL does not change.
7. Request a CVE through the advisory only when appropriate and only with
   maintainer authorization. Requesting a CVE does not make the advisory
   public. Publish the advisory only after maintainer authorization and
   coordination with the reporter; publishing deletes the temporary private
   fork.
8. Credit reporters through the advisory credit mechanism if they accept.
   Keep the final advisory, package version, and any release notes aligned.

## Administrative settings and verification

State observed during the December 2026 audit:

| Setting | Observed state |
| --- | --- |
| Private vulnerability reporting | Enabled |
| Dependabot alerts / dependency graph | Enabled (HTTP 204 from vulnerability-alerts endpoint); SBOM export lists GitHub Actions only |
| Dependabot security updates | Enabled |
| Secret scanning | Enabled |
| Push protection | Enabled |
| Secret scanning non-provider patterns | Disabled |
| Secret scanning validity checks | Disabled |
| Code scanning default setup | Configured for `actions` and `c-cpp`, default query suite, weekly schedule |
| Default workflow token permissions | `read`; Actions cannot approve pull request reviews |
| Actions policy | All actions allowed; SHA pinning not enforced by policy |
| Rulesets / branch protection | None |
| Repository environments | `copilot` exists without protection rules; no workflow uses it |
| Releases / tags | None present |

Read-only verification commands:

```sh
gh api repos/daviduhden/haskell-openbsd --jq '.security_and_analysis'
gh api repos/daviduhden/haskell-openbsd/vulnerability-alerts
gh api repos/daviduhden/haskell-openbsd/automated-security-fixes
gh api repos/daviduhden/haskell-openbsd/private-vulnerability-reporting
gh api repos/daviduhden/haskell-openbsd/actions/permissions
gh api repos/daviduhden/haskell-openbsd/actions/permissions/workflow
gh api repos/daviduhden/haskell-openbsd/code-scanning/default-setup
gh api repos/daviduhden/haskell-openbsd/rulesets
```

### Enable generic secret scanning patterns and validity checks

This enables non-provider patterns (including generic private keys and
structured secrets) and validity checks. Verify afterwards with the
`security_and_analysis` read command above.

```sh
gh api --method PATCH repos/daviduhden/haskell-openbsd --input - <<'JSON'
{
  "security_and_analysis": {
    "secret_scanning_non_provider_patterns": {
      "status": "enabled"
    },
    "secret_scanning_validity_checks": {
      "status": "enabled"
    }
  }
}
JSON
```

Generic-pattern push protection also requires selecting generic patterns in the
repository's push-protection pattern configuration in repository settings.

### Ensure private reporting, alerts, and security updates stay enabled

These commands are idempotent checks for features already enabled; they are
listed for recovery if a setting is accidentally changed:

```sh
gh api --method PUT repos/daviduhden/haskell-openbsd/private-vulnerability-reporting
gh api --method PUT repos/daviduhden/haskell-openbsd/vulnerability-alerts
gh api --method PUT repos/daviduhden/haskell-openbsd/automated-security-fixes
```

### Enforce full-length action SHA pinning

All workflows already use full commit SHAs, so enabling repository policy
enforcement matches the current files:

```sh
gh api --method PUT repos/daviduhden/haskell-openbsd/actions/permissions --input - <<'JSON'
{
  "enabled": true,
  "allowed_actions": "all",
  "sha_pinning_required": true
}
JSON
```

### Protect the default branch

This ruleset targets `main` and blocks deletion, non-fast-forward pushes, and
unverified commits. The repository already signs commits and configures Git to
sign commits and tags. It does not require pull requests or manual CI status
checks, because the OpenBSD CI workflow is intentionally manual-only and a
single maintainer must remain able to push legitimate changes. With no bypass
actors configured, the repository owner remains subject to the rules but can
still push signed commits and edit the ruleset if an emergency requires it.

```sh
gh api --method POST repos/daviduhden/haskell-openbsd/rulesets --input - <<'JSON'
{
  "name": "Protect main branch",
  "target": "branch",
  "enforcement": "active",
  "conditions": {
    "ref_name": {
      "include": [
        "~DEFAULT_BRANCH"
      ],
      "exclude": []
    }
  },
  "rules": [
    {
      "type": "deletion"
    },
    {
      "type": "non_fast_forward"
    },
    {
      "type": "required_signatures"
    }
  ]
}
JSON
```

After creating the ruleset, verify the effective rules with:

```sh
gh api repos/daviduhden/haskell-openbsd/rules/branches/main
```

When the project starts creating release tags, add an equivalent tag ruleset
for `refs/tags/v*` with `deletion`, `non_fast_forward`, and
`required_signatures` rules. Do not create it before a release-tag convention
exists.

Dependency Review runs on pull requests to `main`. After observing its first
successful pull-request run in GitHub, you may optionally add its check context
to a ruleset as a required status check. Do not require the manual `CI`
workflow as a pull-request check, because it does not run automatically on
pull requests.
