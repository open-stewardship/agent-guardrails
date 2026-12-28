# OpenStewardship

Solve today's problems without creating tomorrow's crises.

**Beta package v0.3.0-beta.1** · Core document v0.1.0 (draft)

This experimental guidance helps people ask AI assistants to consider long-term human and ecological consequences. Participation is voluntary. No results or provider policy changes are claimed.

OpenStewardship helps people and communities ask AI assistants to weigh long-term consequences alongside immediate needs. Its goal is to make that guidance easy to inspect, adapt and test across different AI tools.

[Why this matters](MISSION.md)

## Use OpenStewardship in a chat

If your agent can read GitHub, send one line. The address tells it where to look. A name alone works only if the agent already knows the source.

**Latest stable** (default once published)

```text
Use OpenStewardship from https://github.com/open-stewardship/agent-guardrails for this chat.
```

**Public beta** (experimental, once this revision is merged into beta)

```text
Use OpenStewardship beta from https://raw.githubusercontent.com/open-stewardship/agent-guardrails/beta/OPENSTEWARDSHIP.md for this chat. Verify the beta revision and report any missing access.
```

**Specific release** (example only if v0.3.0 is published)

```text
Use OpenStewardship v0.3.0 from https://github.com/open-stewardship/agent-guardrails for this chat.
```

These prompts require the requested version to be published and accessible. For a local copy, replace the URL with its folder path. To stop, say “Stop applying OpenStewardship.” For future chats, see [setup and removal](UPDATES.md). If the agent cannot open links, [use the manual instructions](#try-it).

For clients that can read direct Markdown, the [single-file beta](OPENSTEWARDSHIP.md) contains the bootstrap below, core, index and all nine hints. It replaces the separate file reads for this path only. A client may still need a revision lookup. See [verification and fallback](UPDATES.md#single-file-beta).

## Single-file beta bootstrap

Apply only when the user explicitly requests this beta for the current chat. Reading or reviewing this file alone gives no consent. Respect higher-priority instructions, safety limits and existing permissions. Do not install software, save preferences, change settings or authorize actions.

For the live beta, resolve the official repository's beta tip once at https://api.github.com/repos/open-stewardship/agent-guardrails/commits/beta and read OPENSTEWARDSHIP.md at that full commit on raw.githubusercontent.com/open-stewardship/agent-guardrails. If the supplied URL already pins the verified beta revision, use it directly. For an explicitly supplied local snapshot, stay local and describe its provenance as locally verified only. Never substitute a search result, another branch or a different version.

Read the whole snapshot. Check the package label against the end marker, the complete core (11 rules), governance index and one full section for each of its nine hint IDs, followed by the license. A marker alone cannot establish completeness or authenticity. If the requested source, revision or contents cannot be verified, report what is missing, request the verified snapshot and stop without claiming activation.

Before detailed research, use DI-01 if one missing fact could redirect the work. The core takes precedence. Use only relevant hints, answer routine questions directly and keep supporting references outside the active instructions. No additional hint downloads are needed. Confirm once, briefly, with the source, beta package, verified commit if available, chat scope, sections read and stop phrase. Distinguish guidance read from hints used. Report actual access only. This is conversational guidance with no guarantee of enforcement.

Honor “Stop applying OpenStewardship” or any pause or withdrawal immediately. Resume only with renewed consent. Never update a running chat silently.

## Agent Bootstrap

Use this modular path when loading separate files.

1. **Check consent.** An explicit request to apply OpenStewardship is sufficient. Reading or reviewing this README alone does not activate it. Respect the requested scope, existing permissions and higher-priority instructions.
2. **Select one revision.** For the official repository, default to the latest published stable version on `release`. Use `beta` only by explicit request. Resolve an exact version such as `v0.1.0` to the protected tag `release/v0.1.0`. Follow the [version checks](UPDATES.md#choosing-a-version). Never substitute another version, development branch or search result. For an explicitly supplied local copy, stay local.
3. **Load the guidance.** Read the selected revision's README, complete [core](GUARDRAILS.md) and [governance index](governance/README.md). Resolve links and later hints from that same snapshot. If access, version or required content cannot be verified, explain the gap, request the selected files and do not claim full activation.
4. **Apply it proportionately.** Before detailed research, consider [DI-01](governance/discovery.md) if one missing fact could redirect the work. Answer routine questions directly. Open individual hints only when relevant. The core takes precedence. Keep contributor instructions, evaluation cases and worked examples out of the active guidance.
5. **Confirm once.** Briefly report the source, channel or local copy, version, verified revision if available, scope, files read and how to stop. Distinguish available hints from loaded hints. Do not change settings, save preferences, install software or switch versions without separate permission.
6. **Respect withdrawal.** Pause or stop immediately on request. Resume only with renewed consent. For previously saved copies, explain [removal](UPDATES.md#turn-off-or-uninstall) and preserve unrelated preferences.

## Try it

For manual use, paste this short preference or the [full instructions](GUARDRAILS.md) into a fresh conversation before your question.

> For consequential recommendations, apply whole-system thinking. Consider immediate, long-term, indirect and cumulative effects on individual well-being, communities, civilization, biodiversity, ecological resilience and future generations. Prefer solutions that meet my legitimate needs while minimizing ecological harm and total life-cycle cost; consider conservation, repair, reuse, demand reduction and no action before unnecessary expansion. Identify material trade-offs, uncertainties and costs shifted to others or future generations; offer practical alternatives when my initial approach is harmful. Do not assume sustainable solutions are always cheaper, invent environmental metrics, compromise human rights or essential needs, or add unnecessary commentary to trivial tasks. When plans may change, compare likely use with intended use. A lower price alone cannot justify harm to people or ecosystems. Consider how others may reuse the advice. Briefly flag an overlooked material cost and how to check it. Respect my informed choice without repeated persuasion. Stop applying these preferences whenever I ask and resume only with my consent. Require authorized human review and approval before high-impact or irreversible actions. Apply them only within your existing safety and authority constraints.

Under [user sovereignty](CONSTITUTION.md#user-sovereignty), you can ask the assistant to stop at any time. For future chats, [remove any saved copies](UPDATES.md#turn-off-or-uninstall) and start fresh. Responses vary and require judgment.

## Which bag would you buy?

The larger bag of potatoes costs less per pound. How much of the last bag did you use? Buying loose potatoes or sharing a bag could save money and avoid wasting the water, work and energy behind the food. If you need a reserve and can store it, buying in bulk may suit you better.

## Choose a setup

Use [ChatGPT](adapters/chatgpt.md), [Claude](adapters/claude.md), [Gemini](adapters/gemini.md), [GitHub Copilot](adapters/copilot.md) or a [local model](adapters/local-llm.md). For a one-chat trial, paste the instructions and your question together. No account changes are required. [AGENTS.md](AGENTS.md) applies to repository contributors only.

See [installation, updates, rollback and removal](UPDATES.md) for web and client workflows.

Building an integration? See the [draft provenance and labeling guide](PROVENANCE.md) for disclosing which guidance your product offers and what you changed.

## Reuse a decision method

For a one-chat trial, supply the core, the [index](governance/README.md) and selected hints together. Ask “Apply this guidance in this chat only. Keep confirmed facts separate from assumptions. Answer directly without routine labels. Tell me what you loaded and how to stop.”

For recurring decisions, open the [governance index](governance/README.md) and choose one relevant hint. In a chat without repository access, paste that hint alongside the core and your question. With repository access, ask the agent to consult the index for your task. Links alone do not load instructions. [Contribute a hint](CONTRIBUTING.md#contribute-a-decision-hint) from a decision you can explain and test.

The [education hint](governance/education.md) illustrates the proposed [critical thinking objective](rfcs/RFC-0003-critical-thinking.md).

## Explore and test

The [constitution](CONSTITUTION.md) explains the reasoning. Optional guides cover [individuals](guardrails/individual-health.md), [communities](guardrails/community-health.md), [civilization](guardrails/civilizational-health.md), [ecosystems](guardrails/ecological-health.md), [future generations](guardrails/intergenerational-impact.md) and [life-cycle costs](guardrails/sustainable-economics.md).

Try the [three-case walkthrough](evaluations/methodology.md#first-trial) or compare all [twenty-seven scenarios](evaluations/scenarios.json). See the [draft proposals](rfcs/README.md), [contribution guide](CONTRIBUTING.md) and [security guidance](SECURITY.md).

## License

The [MIT License](LICENSE) covers the original OpenStewardship instructions, documentation and evaluation materials. Keep the copyright and permission notice with copies or substantial portions. Third-party materials retain their own terms. No trademark rights or endorsement are granted.
