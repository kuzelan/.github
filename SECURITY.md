# Reporting a security concern

[Report a vulnerability privately to Kuzelan](https://github.com/kuzelan/.github/security/advisories/new) using a signed-in GitHub account. This central route is also available if you are unsure which repository is affected. You can reach it from the [handbook security page](https://github.com/kuzelan/.github/security) under **Report a vulnerability**.

Please keep details out of public issues, discussions, pull requests and CI logs. If an affected repository provides its own private reporting instructions, follow them there.

## What to report

Report a suspected isolation failure, unintended access, disclosure of sensitive data, compromised build process or flaw that could invalidate a security claim. If you are unsure whether a finding has security impact, start privately. You can report a concern without a working exploit.

Share whichever of these details you have.

- The affected repository, revision or release, platform and configuration.
- What access or information you expected to be protected and what you observed.
- A minimal reproduction using synthetic data, or the reasoning behind your concern.
- Any relevant assumptions, workarounds and preferences about public credit.

Only test on systems you own or have permission to assess. Stop if you encounter someone else's data. Omit credentials, personal data and confidential logs. If a credential is exposed, its owner should revoke or rotate it promptly.

## Scope and disclosure

Kuzelan is experimental. We welcome reports against public work, including documentation and build instructions. There are currently no supported production releases. Check each project's policy for version-specific coverage.

Maintainers use the private report to assess impact, request clarification and coordinate any fix or correction. A finding may require withdrawing a claim or repeating a verification run. Please coordinate public disclosure with the maintainers so affected users can act on accurate guidance. We make no commitment to a particular response time.

For harassment or other community concerns, use the [conduct reporting process](https://github.com/kuzelan/.github/blob/main/CODE_OF_CONDUCT.md).
