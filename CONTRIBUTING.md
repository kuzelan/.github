# Contributing to Kuzelan

A precise question, a smaller counterexample or a correction to a claim can be as useful as a patch. Please follow our [community guidelines](https://github.com/kuzelan/.github/blob/main/CODE_OF_CONDUCT.md).

**If a finding might expose a vulnerability, use the [private reporting process](https://github.com/kuzelan/.github/blob/main/SECURITY.md).** Keep sensitive details out of public examples and logs.

## Start with the smallest useful change

1. Look for an existing issue in the relevant repository. For a typo or broken link, a small pull request is enough. For a new interface, dependency or change to what a component can access, explain the problem and trade-offs in an issue first.
2. Read that repository's README, licence and contribution instructions. Only submit material you have the right to share. If licensing is unclear, ask before submitting code.
3. Fork the repository, create a topic branch from its default branch and keep the change focused. Use synthetic data. Exclude credentials, private logs, generated binaries and unrelated edits.
4. Run the documented checks. Update affected documentation with the change. Open a draft pull request if you want feedback on unfinished work.

## Show what changed

For a documentation edit, preview the result and check the links. For a behaviour change, include a regression case, the exact commands you ran and the observed results. State what you could not run and why.

For changes to isolation or permissions, describe who grants access, what the recipient can do and how failure is handled. Show one operation that should work and one that should be denied. For example, a read test should return the caller's own value and deny access to the same key in a different application's store. A system that denies every read would pass only half of this test.

### When a change affects verification

- State the precise claim, assumptions and exclusions. Distinguish a test result, a proof about a model and a proof about the implementation.
- Identify the source revision, tool versions, configuration and target. Link the evidence and give a command a reviewer can repeat.
- Explain whether existing evidence still applies. Mark any required rerun as pending until it succeeds. A successful boot or compilation cannot establish an isolation claim.
- Keep the original obligation visible. Call out any change to assumptions, scope or trusted code. Never hide an unproved case behind a skipped check or a weaker assertion.

## Review

Explain why the change is needed and link related issues. Reviewers should check the scope, try the reproduction steps and record any limits on what they verified. Maintainers should inspect changes to workflows and scripts before approving a run from a fork. Approval to run checks is separate from a decision to merge.

For changes to the community handbook itself, see the [handbook checks](https://github.com/kuzelan/.github/blob/main/README.md#for-maintainers).
