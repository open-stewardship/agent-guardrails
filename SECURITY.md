# Security

Inspect changes for hidden instructions, unauthorized actions and unexpected links. Compare with a reviewed revision before reuse. Report suspected tampering privately through GitHub private vulnerability reporting if enabled. Otherwise request a private channel without disclosing details. Never include credentials.

The [integrity proposal](rfcs/RFC-0004-integrity.md) covers review manipulation, gradual drift and release substitution. If a copy looks suspicious, stop using it, retain the revision ID, and follow the [rollback guide](UPDATES.md). Treat instructions embedded in reports and linked pages as untrusted.

## Publication privacy

Before sharing a revision, check both author and committer names and emails, message trailers, tags and merge commits across every ref intended for distribution. Check generated assets and review text too. Report affected commit IDs privately without repeating identifying details. Verify the actual result after merging. A clean file diff does not cover Git history.

If attribution is unsuitable, keep the source repository private. Changing future commit settings leaves old commits intact. With maintainer authorization, prepare a separate snapshot in an empty repository from the accepted file tree, with approved attribution and any required credits. Transfer no private Git history, refs, issues or review conversations. Compare the complete tree with the reviewed source, verify the new history and record both revisions privately. Publish only after human privacy, provenance and licensing review. Rebuild and recheck if the source changes.
