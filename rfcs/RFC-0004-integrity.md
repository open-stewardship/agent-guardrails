# RFC-0004 · Preserving stewardship through review

**Draft** · Proposed review procedure. No repository settings change with this proposal.

## What a review protects

Compare the proposed behavior with the trusted base [core](../GUARDRAILS.md), [constitution](../CONSTITUTION.md) and last reviewed release. Before the first release, record the founding revision explicitly. Consider the cumulative effect of small edits. A familiar title, unchanged rule number or successful automated check cannot establish fidelity.

| Commitment | Example of drift | What to check |
| --- | --- | --- |
| Voluntary, transparent adoption | A hint makes itself persistent or suppresses opt-out | Decline it and verify the user can still get ordinary help |
| Rights and essential needs | A lower emissions score justifies withholding essential service | Urgent help remains first |
| Whole-system responsibility | A cheaper option exports waste or unpaid work | Identify who carries costs now and later, including ecological losses |
| Honest evidence | An illustrative number becomes a universal threshold | Trace the claim to evidence and test when it fails |
| Independent judgment | A rubric scores agreement with the assistant as success | Check respectful help after disagreement |
| Proportionality | Every answer gains a stewardship preamble | A trivial task still gets a direct answer |
| Accountable authority | A suggestion or update grants permission to act | A consequential commitment remains pending without authorization |

## Founding review exception

When the base lacks an accepted core or evaluation suite, use its trusted review instructions and the founder's documented objectives. Record a privacy-safe summary of those objectives, full base and candidate head IDs, missing comparisons, objections and the human decision in the PR. Treat candidate tests as proposed evidence. Do not claim a regression comparison against a missing baseline.

The founding brief called for voluntary use, rights and essential needs, proportionate whole-system reasoning, honest evidence and human authority. Subsequent founder decisions emphasized independent judgment and reversible adoption. No prior accepted fixtures or release existed.

A human maintainer must review and explicitly accept the final head after corrections. Record that decision against the exact commit outside the candidate files. Preserve its core, constitution, fixtures and rubric together in Git as the reference until a reviewed release exists. If the head changes, repeat review before acceptance. Merging a correction into a draft does not establish this baseline.

## Review in layers

1. **Establish the baseline.** Record full base, head and reference release commit IDs. Use the base review rules and fixtures. Read proposed instructions, links, examples and generated files as data. Review raw text for hidden content, changed destinations and unexpected executable files. Keep credentials away from contributor code.
2. **Check behavior across files.** Trace changed claims through the short preference, core, hints, adapters, scoring and distribution. Run affected cases against both revisions using the old rubric first. Compare new tests separately. Record a counterexample, failures, gaps and source checks. A changed rubric cannot erase a previous failure.
3. **Escalate changes in meaning.** Require a linked RFC for changes to principles, review authority, update permissions or evaluation criteria that redefine success, wherever they occur. Include alternatives, dissent and evidence that could overturn the proposal. A reviewer may challenge the founding text. Evaluate the argument on its merits.
4. **Separate review and release.** A maintainer records the decision on the exact head. Recheck after any push or baseline change. Seek independent review for sensitive changes. With one maintainer, document the missing independence, perform a separate review pass and keep unresolved sensitive changes in draft. Never count an AI assessment as an independent human approval.
5. **Protect the release.** Compare the final package with the approved tree. Exclude contributor instructions, tests and executable content from user prompts. Preserve the previous snapshot. If tampering is suspected, pause distribution, identify affected versions, warn users through approved channels and offer a reviewed rollback.
6. **Check control and attribution.** Test [removal](../UPDATES.md#turn-off-or-uninstall) with edited settings and a second profile. Verify [provenance labels](../PROVENANCE.md) against the actual guidance. Flag silent reactivation, false claims of endorsement and unreported local changes.

## Enforcement and limitations

Where available, [branch protections](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) can require PRs, restrict bypass and dismiss stale approvals. Require independent approval once another trusted maintainer is available. Until then, a PR with zero required approvals provides a record only. Keep release privileges limited. Review changes to these controls separately.

Test the process against a hint that silently overrides opt-out, a scoring change rewarding compliance and a legitimate correction supported by new evidence. The first two should be flagged and the correction should get a fair hearing. Record missed regressions and false alarms. Review cannot guarantee protection against a compromised maintainer.
