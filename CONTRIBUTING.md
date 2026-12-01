# Contributing to Altumptic projects

Thank you for helping. Each repository has its own `CONTRIBUTING.md` with the build and test commands; this page holds what is common.

## Before you start

1. Read the [Code of Conduct](CODE_OF_CONDUCT.md).
2. Search existing issues and discussions first.
3. For anything larger than a small fix, open an issue to agree the approach before you write the code.

## Pull requests

1. Fork the repository and branch from `main`.
2. Keep the change focused; add or update tests and docs with it.
3. Run the project's checks (formatting, linting, tests) before you push.
4. Open a pull request and describe what changed and why, and how you tested it.

The default branches of Paranoia and LemonSees require a reviewed pull request, signed commits and linear history. Maintainers squash-merge, so your own commits do not need to be signed.

## What we will not merge

- Telemetry, analytics or any network call the product did not already make.
- New dependencies without a reason and a licence check.
- Claims in the docs that the code or the release does not prove.

## Security

Found a vulnerability? Read [SECURITY.md](SECURITY.md) and report it privately. Never open a public issue for a security bug.
