# Using and updating OpenStewardship

**Draft distribution plan.** The [short preference](README.md#try-it), [full text](GUARDRAILS.md) and [hint index](governance/README.md) work from a local copy today. Release notifications require published releases. No automatic installer or update service is active.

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

Build copyable text and an offline page from the same approved commit. Check rendered text against source and test removal and rollback. Review whether [immutable releases](https://docs.github.com/en/code-security/concepts/supply-chain-security/immutable-releases) are available before publication. They protect published assets and tags from edits. Review of the original contents remains essential.
