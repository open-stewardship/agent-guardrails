# Contributing

Report a reproducible example with private details removed. For changes to the core, follow the [RFC process](rfcs/README.md). Submit a focused diff with expected behavior, counterexamples and validation. Maintainers review before merging.

## Submitting a pull request

Fork the repository with the upstream `beta` branch available. Create a topic branch from the latest upstream `beta`. Contributors with write access may create a topic branch here. Commit only the intended files and push to your branch. Explicitly target `beta` in the upstream pull request, even when GitHub suggests `release`. Only the upstream `beta` branch can promote changes to `release` through the [release process](UPDATES.md#maintainer-release-check).

Complete the template and request maintainer review. Address feedback on the same branch. Maintainers check the latest revision against the [review instructions](AGENTS.md) and record their decision before merging. Use the [private reporting process](SECURITY.md) for suspected security issues.

## Changelog and review

Compare the whole PR against [Unreleased](CHANGELOG.md#unreleased) after the last edit. Cover every change affecting users or contributors, including defaults, consent, version selection, updates, removal and review requirements. Explain who is affected and what they need to do. Link the instructions and identify any limits on testing or availability. Keep proposed releases clearly labeled. For internal changes with no observable effect, explain the omission in the PR.

During solo maintenance, only `teichfeld` may decide and personally merge into `beta`, including for their own PRs. Require a fresh independent agent review and passing source validation for the proposed merge before deciding. Record the separate founder review, exact revisions, decision and absence of a second human reviewer. Recheck after any base or head change. Wait if either check is missing or findings remain unresolved. A checklist cannot authorize a merge.

## Refresh the beta snapshot

When the package label, bootstrap, core, index, hints or license change, rebuild [OPENSTEWARDSHIP.md](OPENSTEWARDSHIP.md) in the same PR. Use the [assembly and verification instructions](evaluations/beta-activation.md#snapshot-parity) to compare the whole file. Review source changes first. Never edit the snapshot alone or include test prompts, client transcripts or credentials.

## Contribute a decision hint

Submit one reusable decision method and a matching row in the [governance index](governance/README.md) through a topic branch and pull request. Copy the structure of [EQ-01](governance/equipment.md). Keep each index and hint under 1,000 lines, ideally short enough to scan on one screen. Split growing indexes by topic.

- Give the hint a unique stable ID, draft date, applicable conditions and the decision it helps make.
- State which inputs change the decision. Keep the method and its limits general. Place the worked example and counterexample in [reviewer examples](evaluations/worked-examples.md), outside the operational hint.
- Link each material claim to a source and identify what it supports. Distinguish project judgments, calculations and empirical findings. Include a date and scope for time-sensitive evidence and specify when to recheck it.
- Link a case or supply a reproducible prompt and expected behavior. Use synthetic or anonymized inputs. Exclude private conversation logs, credentials and instructions to execute actions.
- Reviewers should check the source, reproduce the example, test the exception and record the reviewed revision and date in the PR. Correct or retire stale hints through the same process. Changes to core policy require an RFC.

A merged hint is optional guidance. It does not change model weights or create persistent user memory.
