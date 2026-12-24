# Review C# changes

## Establish the comparison

Identify the baseline: pull request, branch, staged, or working-tree changes. Use the requested one or the repository's convention, and state the choice when it is not explicit.
Verify that Glider has loaded the worktree with the after-state. Keep the source stable during the review.

## Map the diff to symbols

Read the ordinary Git diff first. Use `changed_symbols` when declaration identity or classification helps.

| Comparison | Selector |
| --- | --- |
| Branch since its merge base | `{"git":{"mode":"branch","baseRef":"main"}}` |
| Two exact revisions | `{"git":{"mode":"direct","baseRef":"HEAD~1","headRef":"HEAD"}}` |
| Staged and unstaged changes from HEAD | `{"git":{"mode":"worktree","baseRef":"HEAD"}}` |
| Index changes from HEAD | `{"git":{"mode":"staged"}}` |
| Disk changes from the index | `{"git":{"mode":"unstaged"}}` |

Git range strings are rejected. Worktree and unstaged modes include untracked files; set `git.includeUntracked=false` to exclude them.
Git mode omits live symbol keys and does not separate body-only from signature changes.
`afterMatchesWorkspace=false` means that full correspondence is unproved, not that the source is stale. `sourceMatchesWorkspace` covers the source text.

For later pages, keep the selector and pass `comparison.snapshotId` as `git.snapshotId`. Restart after a snapshot mismatch.
File, unsupported-file, and unresolved-hunk lists come on the first page only. Page one list with `view` set to `files`, `unsupportedFiles`, or `unresolvedHunks`.
Check skipped files and completeness even when the symbol page is empty.

### Explicit hunks

Use `hunks` with `beforeFiles` when Git mode cannot express the comparison or when you need body-only versus signature classification.

- Supply full prior text for every file with a before-side: modifications, renames, and pure deletions.
- Match each prior path to its hunk's `beforePath`. Keep both paths for a rename.
- A pure addition needs no prior text. A pure deletion has no after-side path or range.

## Follow impact and behavior

Pass current symbol keys to `analyze_change_impact`. Use `depth` 2 or more only when a bounded transitive view helps.
Page callers, implementations, and overrides with `depth` 1, because each deeper page expands the whole cascade again.
Each list has its own `truncatedForSize` and `nextSkip`. For every referencing file or project, page `find_references` with `groupBy`.

A body-only change can alter behavior. Review conditions, exceptions, state changes, and observable effects.
Deleted declarations, configuration, and project files need separate inspection. An empty symbol result does not approve the diff.
For package or project references, read [dependencies](dependencies.md).
`find_unused_symbols` gives candidates. Check activation and external use before you recommend deletion.

## Report

Check diagnostics and relevant tests at the affected scope, or state the missing evidence.
A review does not authorize edits, publication, or a merge.
Report each finding with its location, consequence, and evidence. Separate confirmed defects from hypotheses, and formatting from correctness.
