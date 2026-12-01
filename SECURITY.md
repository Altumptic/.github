# Security policy

This is the default policy for every Altumptic repository that does not have its own `SECURITY.md`. The full policy, scope and safe-harbour terms are on [altumptic.com/security](https://altumptic.com/security).

## Reporting a vulnerability

Please report privately and do not open a public issue.

- **GitHub:** open the repository's **Security** tab and choose **Report a vulnerability** (private vulnerability reporting is on for our public repositories).
- **Email and PGP:** the address and the key are on <https://altumptic.com/security>
- **Encrypted:** PGP key `117B A978 F332 80B5 12EE 84B5 D278 3C4F DE43 0CA6`, published at <https://altumptic.com/.well-known/pgp-key.txt>
- **Machine-readable:** <https://altumptic.com/.well-known/security.txt>

Include the product and version, the steps that reproduce the problem, the impact you see and how to reach you.

## What to expect

| Step | Target |
| --- | --- |
| Acknowledgement | 72 hours |
| First assessment | 7 days |
| Fix or agreed plan | 90 days by default, sooner if the issue is being exploited |

We credit reporters who want credit and ask for coordinated disclosure.

## Supported versions

Only the latest release of each product receives security fixes.

## How the repositories are protected

- The default branches of Paranoia, LemonSees and this repository require signed commits, a reviewed pull request and linear history, and block force pushes and deletions; the rules apply to administrators too.
- Secret scanning with push protection, Dependabot alerts and Dependabot security updates are on for the public repositories.
- Workflows run with read-only tokens unless a job declares more.
- Private repositories on a free GitHub plan cannot use branch protection or secret scanning. They hold no customer data and are not a release channel.

Releases are verified with checksums, a Sigstore signature and build provenance; each product's `docs/VERIFY.md` shows how.

## Brand

Altumptic projects are created and maintained by [@thefear078](https://github.com/thefear078). Only the channels listed in [the organisation profile](https://github.com/Altumptic) speak for the lab.
