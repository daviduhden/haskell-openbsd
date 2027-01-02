---
name: github-security-integration
description: Use when changing GitHub security policy, private vulnerability reporting, security advisories, Dependabot, dependency review, CodeQL, secret scanning, repository rulesets, or Actions hardening in this repository.
---

# GitHub security integration

## When to use

Activate this skill when a change touches:

- `.github/SECURITY.md`, `.github/VULNERABILITY_REPORT.yml`, or
  `.github/ISSUE_TEMPLATE/`;
- `.github/dependabot.yml`, `.github/workflows/dependency-review.yml`, or any
  workflow permissions, action pins, triggers, or concurrency;
- `docs/github-security.md` or maintainer instructions for advisories, CVE
  requests, repository rulesets, branch protection, environments, secret
  scanning, or code scanning;
- supply-chain features such as SBOMs, artifact attestations, OIDC, or
  OpenSSF Scorecard.

Read `AGENTS.md` first.  Raw library/FFI changes still belong to
`openbsd-haskell-ffi`; CI test behavior belongs to
`ffi-unit-and-integration-tests`; Cabal/version decisions belong to
`cabal-and-abi-compatibility`.

## Repository security model

| Area | Current truthful state |
| --- | --- |
| Languages/ecosystems | Haskell (Cabal), C (no package manager), Perl script (core modules), YAML workflows |
| Dependabot | `.github/dependabot.yml` covers `github-actions` only; Cabal is not supported |
| Dependency graph | Detects GitHub Actions references; Cabal dependencies are absent from the exported SBOM |
| Dependency Review | `.github/workflows/dependency-review.yml` runs on pull requests to `main`; `license-check: false`; fails high+ in runtime/development/unknown scopes |
| CodeQL | GitHub-managed default setup is configured for `actions` and `c-cpp`; no `codeql.yml`; Haskell is unsupported |
| Secret scanning | Enabled remotely with push protection; generic/non-provider patterns and validity checks are admin-pending |
| Private reporting | Enabled remotely; custom form `.github/VULNERABILITY_REPORT.yml`; `SECURITY.md` is the reporter policy |
| Remote protections | No rulesets/branch protection yet; exact admin commands live in `docs/github-security.md` |
| CI triggers | `CI` and `Agent Knowledge Validation` are manual-only; Dependency Review runs on PRs; CodeQL default setup is GitHub-managed |

Never invent email contacts, response deadlines, supported backports, bug
bounties, or guaranteed release commitments in security documentation.  Use
GitHub Private Vulnerability Reporting and the GitHub Security Advisories
workflow as the private channel.

## Procedure

1. **Classify local versus remote changes.**  Commit files for policy, forms,
   Dependabot, Dependency Review, and docs.  Remote settings (secret scanning,
   rulesets, CodeQL default setup, Actions policy, advisory publication, CVE
   requests) require explicit maintainer authorization; document exact UI
   steps and `gh api` commands in `docs/github-security.md` instead of running
   them.
2. **Keep reporting routes synchronized.**  `.github/SECURITY.md`,
   `.github/ISSUE_TEMPLATE/config.yml`, the bug form, `CONTRIBUTING.md`,
   `README.md`, and the custom `.github/VULNERABILITY_REPORT.yml` form must all
   point to `https://github.com/daviduhden/haskell-openbsd/security/advisories/new`
   or the repository Security tab, and must keep ordinary issue reporting
   available.
3. **Do not fake dependency support.**  Cabal has no GitHub Dependabot or
   dependency-graph ecosystem here.  Do not create synthetic manifests,
   incomplete SBOMs, or fake lockfiles.  Keep `dependabot.yml` limited to
   ecosystems actually present and supported.
4. **Keep Dependabot options compatible.**  For SHA-pinned GitHub Actions,
   preserve the trailing `# vX.Y.Z` comment: Dependabot updates the SHA and the
   comment.  Pin actions to full SHAs because Dependabot alerts are not
   generated for SHA-pinned actions; weekly version updates are the coverage.
   Group minor/patch separately from major updates, set a cooldown (the
   repository uses `default-days: 7` to satisfy `zizmor`'s pedantic dependency
   audit and to let releases stabilize), and keep the open-PR limit modest.
   Security updates ignore cooldown.  Do not add labels that do not exist
   unless labels are created administratively.
5. **Respect CodeQL setup exclusivity.**  Default setup and advanced workflow
   setup must not both be active.  While default setup is configured, do not
   add `.github/workflows/codeql.yml` or a config file that implies advanced
   setup.  CodeQL officially supports `actions` and `c-cpp` here, not Haskell.
6. **Harden every workflow.**  Use top-level `permissions: {}` with minimal
   job permissions where possible, pin every external action to a verified
   full commit SHA with a trailing release comment, set `persist-credentials:
   false` on checkout, add `timeout-minutes`, and use scoped `concurrency`.
   Do not use `pull_request_target`, expose secrets to forks, interpolate
   untrusted event fields into shell scripts, or write to the repository from
   a PR workflow.  Dependency Review needs only `contents: read` when not
   commenting on the PR. Keep VM build and privileged test paths in
   independent private directories. Run the build script as `builder`
   and retain the root-only assertions and failure checks.
7. **Avoid unjustified supply-chain machinery.**  Do not add artifact
   attestations without a real release artifact and verification path.
   Do not publish an incomplete Cabal SBOM.  Do not add OIDC without an
   external cloud trust relationship.  Evaluate Scorecard as a score/benchmark
   rather than effective security, and avoid external telemetry or accounts.
8. **Preserve advisory hygiene.**  Document private triage, temporary private
   fork, affected/fixed versions aligned with `openbsd.cabal`, optional CVE
   request authorization, publication only after coordination, and no
   sensitive details in public issues, CI logs, or commits.  Do not publish an
   advisory or request a CVE from an agent task without explicit approval.
9. **Update the knowledge artifacts.**  When adding/removing an action pin,
   update the pin table in
   `.agents/skills/ffi-unit-and-integration-tests/SKILL.md` and any references
   here.  Keep `docs/github-security.md`, `README.md`, and `AGENTS.md` aligned
   with the current remote state observed via read-only `gh api` queries.

## Validation

Static checks on any host:

```sh
yamllint --strict .
actionlint
zizmor --persona pedantic .
git diff --check
git status --short
perl scripts/validate-agent-knowledge.pl --scope worktree
prove tests/agent_knowledge_validator/test_validator.pl
```

Also verify action pins against upstream tags read-only, for example:

```sh
gh api repos/actions/dependency-review-action/git/ref/tags/v5.0.1 --jq .object.sha
```

Read-only remote verification (do not mutate settings):

```sh
gh api repos/daviduhden/haskell-openbsd --jq '.security_and_analysis'
gh api repos/daviduhden/haskell-openbsd/private-vulnerability-reporting
gh api repos/daviduhden/haskell-openbsd/actions/permissions
gh api repos/daviduhden/haskell-openbsd/code-scanning/default-setup
gh api repos/daviduhden/haskell-openbsd/rulesets
```

Do not claim that a remote GitHub feature works merely because its local file
validates.  Distinguish configured locally, enabled remotely, and pending
administrative action in reports.

## Common problems

- **Adding CodeQL advanced workflow while default setup is active.**  This is
  an incompatible duplicate mechanism; leave default setup alone and document
  admin changes instead.
- **Expecting Cabal Dependabot support.**  Dependabot and dependency review
  only see the GitHub Actions references; document the limitation rather than
  creating fake manifests.
- **Expecting SHA-pinned actions in Dependabot alerts.**  Alerts are generated
  for semver references, not SHA pins; version updates still maintain SHA pins
  when the release comment is preserved.
- **Enabling license checks accidentally.**  Dependency Review defaults to
  license checks; this project has no automated license policy, so keep
  `license-check: false` unless a policy is explicitly adopted.
- **Using `pull_request_target` for convenience.**  Dependency Review only
  needs `pull_request` and `contents: read`; avoid privileged triggers and
  repository writes.
- **Editing remote settings or publishing advisories.**  Both require explicit
  maintainer authorization; only provide commands and documentation locally.
- **Using invented security contacts or deadlines.**  Use GitHub Private
  Vulnerability Reporting and state only policies the maintainer established.
- **Breaking the manual CI model.**  The OpenBSD VM workflow is intentionally
  manual and needs a disposable VM; do not make it a required PR check or add
  automatic privileged test runs.

## Maintenance & Continuous Learning

When this skill is used to modify this repository, review it after the
implementation and before reporting completion. Update this skill when the
procedure, tools, configuration, validation commands, safety constraints, or
project assumptions in its area have changed. Add reusable knowledge discovered
during the work and correct guidance that proved inaccurate. Keep examples,
paths, and validation steps current; exclude one-off details that will not help
a future task.

Also review the governing `AGENTS.md`, related skills, and any specialized
agent instructions. Synchronize cross-references and avoid conflicting or
duplicated procedures. Run the repository maintenance validator
(`perl scripts/validate-agent-knowledge.pl --scope worktree`, or its
documented range mode) and the validations above where applicable. Report which
instructions were reviewed/updated and the actual validation result. A failed
or skipped synchronization means the task is incomplete. For a task that
changes agent/skill policy itself, one full final coherence review is
sufficient; rerun checks only after correcting a detected issue.

## References

- `.github/SECURITY.md`
- `.github/VULNERABILITY_REPORT.yml`
- `.github/ISSUE_TEMPLATE/config.yml`
- `.github/ISSUE_TEMPLATE/bug_report.yml`
- `.github/dependabot.yml`
- `.github/workflows/dependency-review.yml`
- `.github/workflows/ci.yml`
- `.github/workflows/agent-knowledge-validation.yml`
- `docs/github-security.md`
- `AGENTS.md`
