# Security Policy

## Supported versions

The project does not maintain separate long-term-support or backport
branches. Security fixes are prepared against the `main` branch and released
in the current package line declared in `openbsd.cabal`. Older package
versions do not receive separate backports unless a published security
advisory states otherwise.

The package targets OpenBSD 7.9 by default and OpenBSD 8.0 when the
`openbsd80` Cabal flag is enabled. Security fixes must preserve both flag
states and are validated against OpenBSD 8.0 in the CI virtual machine, as
described in the README.

## Scope

In scope:

- the Haskell wrappers, typed policy code, and FFI boundary under `src/`;
- the C shim under `cbits/` and the native test fixtures under `test/`;
- the Cabal build configuration, scripts, and GitHub Actions workflows in
  this repository.

Out of scope:

- vulnerabilities in the OpenBSD kernel or libc interfaces themselves;
  report those to the OpenBSD project or the relevant upstream maintainer;
- vulnerabilities in GHC, Cabal, or the `base`, `unix`, `bytestring`, and
  `directory` packages; report those upstream (and tell the project
  maintainer if the `openbsd` package exposes or amplifies the issue).

## Reporting a vulnerability

Use GitHub Private Vulnerability Reporting:

<https://github.com/daviduhden/haskell-openbsd/security/advisories/new>

You can also open the repository's **Security and quality** tab and select
**Report a vulnerability**. Private reporting is enabled for this
repository. Do not report security vulnerabilities in public issues, pull
requests, discussions, or commit comments.

Please keep vulnerability details private until coordinated disclosure is
complete. Do not post proof-of-concept code, exploit details, or sensitive
configuration in public channels. If you are unsure whether an issue is
security-sensitive, report it privately; the maintainer can redirect it if
needed.

A useful report includes:

- the affected package version from `openbsd.cabal` or commit SHA;
- the OpenBSD version and architecture, GHC and Cabal versions, and whether
  the `openbsd80` Cabal flag is enabled;
- a clear description of the vulnerable behavior and the affected API;
- complete reproduction steps or a minimal proof of concept;
- the security impact and any known preconditions or workarounds;
- an optional suggested fix or patch;
- whether you used AI assistance to find or write up the report (optional).

Do not include real credentials, tokens, private keys, or other secrets in a
report. If you accidentally exposed a credential, revoke or rotate it
immediately and mention the exposure without reproducing the secret value.

## Coordinated disclosure

Reports are handled privately through a GitHub repository security advisory.
The maintainer reviews the report, may request clarification in the advisory
conversation, and confirms the affected versions and impact. No response-time
guarantee or fixed disclosure deadline is currently offered.

When a report is confirmed, the fix is prepared in a temporary private fork
attached to the advisory and tested in both Cabal flag states on OpenBSD. The
advisory is published only after coordination with the reporter and, when
possible, after a fixed package version is available. Publishing an advisory
notifies users and makes the affected and fixed versions public.

CVE identifiers can be requested through GitHub Security Advisories when
appropriate. Only the repository maintainer requests a CVE or publishes an
advisory; neither action is automatic.

## Dependencies

The package's direct Haskell dependencies are GHC boot libraries declared in
`openbsd.cabal`; no third-party source is vendored and there is no Haskell
lockfile. GitHub's dependency graph and Dependabot do not currently support
the Cabal ecosystem, so Haskell dependencies are reviewed manually against
OpenBSD and GHC package updates.

External GitHub Actions are pinned to full commit SHAs with version comments
and monitored by Dependabot version updates. Dependency Review runs on pull
requests with vulnerability checks enabled and license checks disabled,
because the repository does not define an automated third-party license
policy. The advisory workflow and administrative procedures are documented in
[docs/github-security.md](../docs/github-security.md).

## Published advisories

Published repository security advisories are listed at:

<https://github.com/daviduhden/haskell-openbsd/security/advisories>
