# C# edits and validation

## Choose the tool

| Intended change | Tool | Preparation |
| --- | --- | --- |
| Rename a symbol and its references | `rename_symbol` | Inspect change impact. |
| Move a type or member | `move_type` / `move_member` | Inspect impact and references that the tool cannot update. |
| Add a type or member | `add_type` / `add_member` | Identify the owning project or container. |
| Replace one member declaration | `replace_member` | Get its key and exact current text. |
| Change or delete an exact range | `replace_range` | Read raw source. |
| Create or rewrite a C# file | `write_file` | Read existing content. |
| Clean up usings or layout | `organize_usings` / `format_document` | Keep the change within the task; formatting covers the whole document. For a linked or multi-targeted file, check the other contexts before you accept removed usings. |

Use file tools for project files and other languages.

## Preview, apply, and inspect

Edits apply by default. Apply a clear, authorized edit directly.
Use `applyChanges: false` for an inspection-only request, unclear scope, or a broad refactor. A preview does not reserve the source against concurrent edits.
After each edit, inspect the application state, workspace update, diagnostics, conflicts, and scope limits, even when `success` is true.

Results contain one unified diff. Set `includeDiff: false` when the next step does not need it, and `includePerFileDiff: true` only for separate file diffs.
Long path lists and diffs are cut; counts such as `filesChanged` stay exact. A cut result does not mean a partial edit.
Use Git for the full list, or rerun a preview with a higher `maxPaths`.
`responseOmitted` means that the outcome did not fit. Verify the file and its diagnostics.

## Guarded edits

For `replace_member`, get `replacementSpans` from `get_symbol_info` and the exact text from `get_source` under the [completeness conditions](discovery.md#read-source).
Exclude outer trivia from `expectedText` and `memberCode`. Select the declaration file for a partial member.
For `replace_range`, read the exact window with `get_file_contents` and `contentMode: "raw"`. Keep whitespace and line terminators in `expectedText`.
A truncated window supplies no exact text; request a smaller one.
Lines and UTF-16 columns are one-based, and the end is exclusive.

After an expected-text conflict, read the current source and construct a fresh edit. Do not remove the check to force a write.

## Refresh the loaded workspace

Glider edits update the workspace. `write_file` can report that a new file stays outside the loaded project.

| Change outside Glider | Action |
| --- | --- |
| Content of existing C# files | Usually none. Use `sync` when watching is disabled. |
| Added, removed, or renamed files; project or reference changes | `reload` |
| Different worktree or solution | `load` its absolute path |

A second `sync` cannot continue a cut list. Check the counts instead.

## Interpret diagnostics

- `add_member` and `add_type` check the new code within their project and target-framework coverage.
- `replace_member` checks the replacement across linked targets, not every caller.
- `replace_range` checks the edited documents. Existing errors can block a guarded edit.
- `write_file` reports only the workspace update. Request diagnostics.

An incomplete check is not a clean check. Do not drop `failOnErrors` because existing errors blocked it.
After a coherent change, use `get_diagnostics` for the affected scope and compare with existing errors.
For broad cleanup, page groups with `diagnostic_hotspots` and `groupBy=project` or `groupBy=id`.

If types are missing because the project needs a restore or generated artifacts, such as COM interop assemblies, build them, then `reload`.
