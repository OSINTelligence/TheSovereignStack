# Rules for AI agents working in this repository

This repository is the source of the live site of *The Sovereign Stack*. GitBook Git Sync publishes `docs/` from `main` and writes GitBook-side edits back to `main`. **A merge to `main` is a publication.**

1. **Never push to `main`.** Work on a branch and open a pull request. The author checks the GitBook preview and merges. A ruleset on `main` enforces this.
2. **Never edit `gitbook-docs.yaml` or change Git Sync settings.** Reconnecting Git Sync can overwrite the whole space.
3. **Follow [EDITORIAL_POLICY.md](EDITORIAL_POLICY.md) for every change under `docs/`.**
   - Classify the change by kind.
   - A substantive change gets a dated revision-history entry on the page.
   - Sealed evidence is never edited.
4. **Numbers and claims come from the sealed source** (receipts, seal records, sidecars), never from memory or estimation.
5. **Page files:** never rename, move or delete one without the author's explicit approval and a redirect in the same change. A new page needs an entry in `docs/SUMMARY.md`.
6. **Keep GitBook markup intact:** block syntax (`{% embed %}`, `{% tabs %}`) and the asset paths under `docs/.gitbook/assets/`.
7. **Every pull request** adds one plain-words line to `CHANGELOG.md` and completes the pull request template's checklist.
8. **No em-dashes in new text.** Existing text is left as is.
9. **Auditing agents don't edit.** An agent that audits the record against code reports findings to the author as notes and does not edit `docs/`.
