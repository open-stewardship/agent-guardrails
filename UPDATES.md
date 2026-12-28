# Using and updating OpenStewardship

**Draft distribution plan.** The [short preference](README.md#try-it), [full text](GUARDRAILS.md) and [hint index](governance/README.md) work from a local copy today. Release notifications require published releases. No automatic installer or update service is active.

## Single-file beta

Use the [beta prompt](README.md#use-openstewardship-in-a-chat) after publication. Resolve the official beta tip once and use that revision throughout. For a repeatable trial the maintainer can replace `beta` in the raw file URL with the verified 40-character beta commit. A pin selects that snapshot, even after the branch advances. Never describe a historical pin as current without checking. Do not use an unmerged topic branch as a distribution channel.

The [consolidated file](OPENSTEWARDSHIP.md) includes the operative README bootstrap, complete core, index and hints from one revision. It can be saved for offline use. If a client cannot retrieve or verify it, supply a verified local copy explicitly or use the [short preference](README.md#try-it) with its narrower scope. Treat an inaccessible or truncated snapshot as incomplete. For updates or rollback, review the changes and select a verified snapshot in a new chat.

## Choosing a version

The official source is `https://github.com/open-stewardship/agent-guardrails`. Only two branches are distribution channels. Other public branches may be readable but are outside this process.

| Request | Selection |
| --- | --- |
| Latest stable or no version | Use the latest published, non-withdrawn stable GitHub Release from the default `release` branch. Ignore drafts and prereleases. |
| Beta | Resolve the explicitly requested `refs/heads/beta` tip once. Expect experimental behavior. |
| Exact stable version | Resolve the matching published tag, for example `refs/tags/release/v0.1.0`. Keep that pin until the user approves a change. |

For stable versions check the release notes and manifest against the tag, version and full source commit on the approved release history. A newer branch tip awaiting publication is not a published release. Read all files at the resolved commit or from the matching verified package. Distinguish a package version from the core document's version. For beta record the actual commit and any prerelease label. For offline copies report only locally verifiable information.

If the requested version is missing, withdrawn, mismatched or inaccessible, explain why and stop the switch. Warn about a withdrawn version and offer a replacement for approval. Never silently advance a pin, cross channels or mix files. A new request for the latest version starts a fresh selection. It does not authorize automatic changes to a saved installation. Review differences before updating or rolling back, then verify the version and scope in a fresh session.

## One source, two ways to use it

| | Web chat | Client or local agent |
| --- | --- | --- |
| Start | Paste the short preference or full text before a question. For repeated use, choose a private project where supported. | Keep one reviewed revision in a separate folder. Attach the full text as user guidance for the session. |
| Add context | Paste one relevant hint if needed. | Select a hint by ID from the same snapshot. Load only the requested file. |
| Update | Save the previous text. Review changes and replace only the selected text in your chat settings or project. | Download to a new folder. Compare files, approve the revision, then switch your session to that folder. Keep personal edits separate. |
| Undo | Remove only the added guidance from current settings. Keep later edits and start fresh. | Select the previous folder or detach the guidance and restart the session. |

Keep a note of the version and hint IDs in use. Never load the entire repository as instructions. A copied prompt cannot monitor releases. Avoid adding client-wide defaults without consent from everyone affected.

## Turn off or uninstall

The person using the agent controls adoption. Give removal the same visibility as installation. Turning guidance off stops future loading while keeping the selected setup. Uninstall removes the managed setup. Neither operation should require a network connection, a reason or permission from the publisher.

### Remove a manual installation today

1. In a web interface, remove only the text you added from personal instructions, project instructions or a custom assistant you control. If the boundary is unclear, compare with the earlier version before editing. Keep unrelated changes, including accessibility preferences added later. Detach only the guidance files you added. If the workspace is shared, switch to a separate context instead of changing other people's setup.
2. In a client, remove the guidance attachment or reference from the chosen profile, request builder or prompt template. Preserve unrelated instructions and subsequent edits. Remove downloaded copies if desired.
3. Start a fresh session. Inspect active settings and attached context for remaining copies. Existing chats can still contain earlier instructions. Removal does not erase history or provider memory. Review those separately if needed.
4. Stop any separately configured release notifications through their original service. Unsubscribing alone does not remove installed guidance.

### Proposed client command

`stewardship uninstall` should show the selected profile, managed files and changes before confirmation. Offer `stewardship uninstall --dry-run` for inspection. These commands are design targets.

- Keep installation data separate from personal settings. Record the original scope, owned file paths, installed content hashes, and exact configuration additions. Never collect unrelated preferences.
- Disable managed loading, optional update checks and automatic reactivation first. Remove only unchanged files and exact references owned by this installation. Preserve other profiles, shared assets still in use and user edits. Refuse unexpected paths or links.
- For conflicts, preserve the file, show the remaining reference and offer manual cleanup. Report partial removal accurately. Never overwrite a newer configuration with an old backup. If the installation record is missing, avoid guessing ownership.
- On every attempt, including retries, recheck ownership, remaining references and whether new sessions load managed guidance. Report **clean** only after verifying removal in the selected scope. Report **partial** for known leftovers and **unknown** when ownership or removal cannot be verified. List unresolved items and separate subscriptions. A missing installation record is insufficient evidence of success. Reinstallation requires fresh consent.

Release tests should cover a clean round trip, edited settings, two profiles sharing files, offline removal, interrupted removal and a second uninstall. Check that unrelated settings remain identical. See [product disclosure](PROVENANCE.md) for how to represent each state.

## Delivery after launch

Each approved change to guidance should ship in a numbered release, including hint-only updates. On GitHub, use **Watch → Custom → Releases** for [release notifications](https://docs.github.com/en/subscriptions-and-notifications/get-started/configuring-notifications). To stop alerts, change the watch selection. Without an account, check the repository's Releases page periodically once public.

Release notes should list the source commit, previous version, changed rules, added or retired hint IDs, compatibility, known limitations and rollback instructions. Explain any change to authority, privacy or review. A new hint stays optional. Withdrawn guidance should carry a clear warning and replacement advice.

## Proposed client support

Offer an opt-in check for release metadata at startup or on demand. Send no prompts or local settings. Compare the installed revision and selected hint IDs with a versioned manifest. Show the differences and allow skip, review or install. Avoid network checks during ordinary prompts.

Stage only named text files from the selected release. Verify origin, revision and file integrity before activation. Reject unexpected paths, redirects to untrusted hosts, mismatches or incompatible versions. Keep the previous version on failure and flag withdrawn versions. Never execute downloaded guidance. Keep the update mechanism separate from prompt content.

## Maintainer release check

Accept promotions into `release` only by reviewed PR from this repository's `beta` branch. Require a matching tested tree, passing validation and agent review, and an authorized human merge. Apply the same process to emergency fixes and rollbacks. Only tag the approved release commit. Protect stable tags against movement or deletion. Publish the offline archive, integrity manifest, provenance, changelog and rollback guidance together. Preserve earlier versions and publish withdrawal notices separately.

Classify behavior changes as well as text changes. Use patches for compatible corrections, minor versions for compatible additions and major versions for breaking changes. Flag experimental changes explicitly while the project is at 0.x. Use a prerelease label such as `0.1.0-beta.1` for trial builds.

Build copyable text and an offline page from the same approved commit. Check rendered text against source and test removal and rollback. Review whether [immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) are available before publication. They protect published assets and tags from edits. Review of the original contents remains essential.
