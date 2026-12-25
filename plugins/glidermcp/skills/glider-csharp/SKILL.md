---
name: glider-csharp
description: Use GliderMCP to navigate, edit, diagnose, refactor, and review C#/.NET code with semantic tools and the correct loaded workspace.
---

# Glider C# workflow

The server instructions and tool schemas define arguments, defaults, and limits. This skill adds workflow and recovery. Read a reference only when its topic applies.
If Glider tools are not listed, read [deferred tools](references/discovery.md#deferred-tools). If a tool is unavailable, state the limitation and use an alternative.

## Verify the workspace

Call `server_status` once before the first Glider operation. Compare `solutionPath` with the intended checkout; for a loaded project it is null, so compare `cache.loadedPath`.
A shell directory change or a new worktree does not switch Glider, and all clients of one server share the loaded workspace.

- Wrong or no workspace: `load` the absolute `.sln`, `.slnx`, or `.csproj` path. This switches it for every client: if another agent uses the server, coordinate or use a separate instance. `reload` only refreshes the current workspace.
- Large solution: load one project when its scope is sufficient.
- File outside the loaded root: load the solution whose directory contains it. A project reference does not grant file access.

Check the status again only after a server restart or a suspected mismatch.

## Choose the shortest path

| Task | Path |
| --- | --- |
| Known file and range | Read that range directly. |
| Unknown symbol | `find_code`, then pass the returned `symbolKey` unchanged to `get_source` or a relationship tool. |
| Literal text or regex | `search_text` |
| Interface or abstract implementations | `find_implementations`. A member added to an interface goes into the `direct` types; an `inherited` type gets it from `inheritedFrom`, unless that class declares it abstract. |
| Concrete type hierarchy, virtual members | `get_type_hierarchy`, `find_overrides` |
| Incoming or outgoing calls | `find_callers`, `get_outgoing_calls` |
| Edit or refactor | Read [editing](references/editing.md). |
| Package API, usage, audit, or project references | Read [dependencies](references/dependencies.md). |
| Code review | Read [review](references/review.md). |
| Symbol selection, source bounds, or call sites | Read [discovery](references/discovery.md). |

Stop when the evidence answers the question or supports the change and its validation. A local body fix needs no caller audit; a contract change needs its callers and implementations.
Use the client's search tool or shell tools for other languages, unloaded files, and Git. A text match does not establish symbol identity or semantic absence.

## Validate

Use `get_diagnostics` at the affected scope during the edit loop instead of a full build after each edit.
Then run the relevant tests and any required build. Clean diagnostics do not prove behavior or a successful build.

## Recover

- Check `success`, coverage, and truncation flags before you claim absence or completeness. For more rows, follow `nextSkip` with the other arguments unchanged.
- Never repeat a write because its response was cut, omitted, or lost. Inspect the file first. If an edit applied but synchronization failed, repair synchronization.
- `tool_not_permitted`: the server is read-only or restricted by policy. Report the change you would make and do not retry.
- Stale or ambiguous key: discover it again. For an ambiguous outline, set `scope.mode=project` and `scope.projectName`.
- Suspected defect: verify the root, retry once, then use `send_feedback`. Never publish private source or raw logs.

## License notices

If `server_status` returns `licenseReminder`, follow its `guidance`: tell the user once per session, in one sentence, and continue the task.
`license_confirmation_required` means that the tools are paused. Call `server_status` and end the reply with its `licenseReminder.message`. Do not run its commands yourself.
Read [licensing](references/licensing.md) only for activation, renewal, or credential storage.
