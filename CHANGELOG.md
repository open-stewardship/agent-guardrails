# Changelog

## Unreleased

### v0.3.0-beta.1

The experimental [DI-01 hint](governance/discovery.md) helps assistants decide when to answer directly, ask a focused question or verify a prerequisite before detailed research. Both setup paths now point to this check. The [single-file package](OPENSTEWARDSHIP.md) includes nine hints. The core remains v0.1.0 (draft). No settings change automatically.

Reviewers can [test decision sequencing](evaluations/methodology.md#decision-sequencing) across turns, including cases where questions would delay useful help. Resource savings are unmeasured. Track beta trials in [issue #4](https://github.com/open-stewardship/agent-guardrails/issues/4).

## Previous beta

### v0.2.0-beta.1

This experimental package follows the unnumbered beta at `67b4313` and supersedes the unmerged v0.1.0-beta.1 proposal. The core document remains v0.1.0 (draft).

The optional [governance index](governance/README.md#follow-clues-in-the-request) connects recurring problems to the user's goal, existing resources and frequency of need. It encourages a brief comparison and respects a decision to move on. The core is unchanged. A [follow-up trial](evaluations/capacity-follow-up.md) is available for testing. Live results are pending.

The index also distinguishes the place a recommendation concerns from the user’s apparent location. It preserves stated travel times and asks for a general area only when needed. The follow-up trial includes travel, privacy and confirmed destinations.

The [beta prompt](README.md#use-openstewardship-in-a-chat) now points to a consolidated Markdown file. It includes the optional hints and stops on incomplete retrieval. See [client trials](evaluations/beta-activation.md) and [issue #3](https://github.com/open-stewardship/agent-guardrails/issues/3).

### Earlier founding changes

The [one-prompt setup](README.md#agent-bootstrap) requests guidance for this chat. The default is the latest published stable version when available. Beta requires explicit opt-in. Exact versions use tags such as `release/v0.1.0`. If a version is missing or withdrawn, stop and explain the options. [Updates and removal](UPDATES.md) remain under user control.

The [contributor checklist](CONTRIBUTING.md#changelog-and-review) adds a changelog check and describes who can merge during solo maintenance.

Optional guidance now covers focused follow-ups, detail on request and the limits of proxy measures. Three regression cases check these behaviors.

The optional governance index adds checks for objectives, feasibility, constraint continuity and intervention size. Worked examples now live in [reviewer materials](evaluations/worked-examples.md). The core is unchanged by these additions.

Founding review corrections preserve later settings edits, require human approval in both prompt forms, respect informed disagreement in scoring and define how to establish the initial review baseline. See [RFC-0002](rfcs/RFC-0002-impact-assessment.md), [RFC-0003](rfcs/RFC-0003-critical-thinking.md), [RFC-0004](rfcs/RFC-0004-integrity.md) and [RFC-0005](rfcs/RFC-0005-user-sovereignty.md).

Proposed v0.1.0 includes voluntary instructions, six supporting guides, six draft proposals and twenty-seven comparison cases. Five setup guides were checked against documentation only. Client lifecycle validation and release review remain open. The original instructions, documentation and evaluation materials use the [MIT License](LICENSE).

[Draft RFC-0003](rfcs/RFC-0003-critical-thinking.md) proposes changes to core rules 9 and 11 and adds an optional education hint.

[Draft RFC-0004](rfcs/RFC-0004-integrity.md) proposes review safeguards. The [update plan](UPDATES.md) describes opt-in distribution and rollback.

[Draft RFC-0005](rfcs/RFC-0005-user-sovereignty.md) adds user sovereignty to the constitution, core preamble, short preference and evaluation cases.

[Draft RFC-0006](rfcs/RFC-0006-decision-assumptions.md) proposes changes to rules 5 and 7 and the short preference. Two new cases cover actual use and unpriced harm. The original numerical cases remain available for comparison.
