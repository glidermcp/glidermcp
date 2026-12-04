---
name: glider-csharp
description: Use GliderMCP to navigate, edit, diagnose, refactor, and review C#/.NET code with semantic tools and the correct loaded workspace.
---

# Glider C# workflow

Use this skill for C#/.NET work when Glider is connected. Follow the installed server's instructions and tool schemas for supported arguments.
If a tool is unavailable, state the limitation and choose an available alternative. This skill does not install or configure servers.

Some clients defer connected tools. When a task needs semantic evidence, check the client's catalog for unlisted Glider tools.
In Codex code mode, list matching names before inspecting one tool's definition.
Read [deferred tools](references/discovery.md#deferred-tools) when the client exposes deferred tools.

## Verify the workspace

A project configuration can preload a solution with `--solution`. The portable plugin leaves the solution choice to the agent.
Call `server_status` before the first Glider operation in a task. Compare `solutionPath` with the intended solution.
For a loaded project, `solutionPath` can be null. Check `cache.loadedKind=project` and compare `cache.loadedPath` with the intended project.
Check `solutionRoot` for the scope of relative paths. Confirm that the load is complete before semantic operations.
A loaded workspace can belong to another worktree. Changing the shell directory does not change Glider's workspace.

- If nothing is loaded, call `load` with the relevant absolute `.sln`, `.slnx`, or `.csproj` path.
- After a worktree switch, load that worktree's solution or project if status still identifies the previous workspace.
- Verify the resulting status before semantic reads or edits. `reload` refreshes the current workspace; it does not select another worktree.
- If the intended workspace is already loading, wait for completion. A load of the same path can join the active operation.
- For a large solution, load the relevant project when its scope is sufficient. Widen the workspace when cross-project evidence is needed.

Glider 20.0.0 `server_status` reports the response limit as `maxResponseChars` (default 40,000; 0 means off). A server launch option sets it, not a call argument.
Glider 20.1.0 can run with read access only, set by `--read-only`, `GLIDER_READ_ONLY=1`, or a policy file. Edit, refactor, and feedback tools are then absent, and a direct or `batch` call returns `tool_not_permitted`.
`server_status` shows the active policy in `toolPolicy`. An invalid machine policy file leaves only `server_status`.
With `includeProjects`, `projects` is `{ paging, items }`, paged by `projectsSkip` and `projectsTake` (default 200), with an optional `pathStyle`. `projectCount` is always the total.
Raw workspace diagnostic messages page with `workspaceDiagnosticsSkip` and `workspaceDiagnosticsTake`. Grouped ones keep one example per group, with an exact `groupCount` and `groupsTruncated`.
`load` and `reload` return the longest project-list prefix that fits, with `projectsTruncated`. Page the rest through `server_status`.

Repeat the status check after a server restart or suspected root mismatch. Do not add a status call before every tool call.
Relative scope paths use `solutionRoot`, which can differ from the repository root and watched directory. Prefer absolute paths when uncertain.
The file tools authorize paths under the loaded solution or project directory. Referenced project membership does not expand this boundary.
For a referenced file outside that root, load the containing `.sln` or `.slnx` whose directory contains the file, then retry.
The watched directory does not authorize file access. A successful read does not establish full-solution compiler health.

Agents connected to the same server share its loaded workspace. Coordinate root changes with other users, or use separate server instances.
A separate Git worktree alone does not isolate the server.

## Native license status

Glider 13.2.0 supports native licenses and a sanitized `license` object in the existing status tool.
Verify the installed build's schemas and CLI help before using this behavior.
Activation requires an eligible paid account, an assigned developer seat, and current account and activation-service availability.
Published package support does not establish that public sales are open.
Status reads local state without a network request. Never request or publish credentials, complete grants, or profile contents.

Production is the default for the CLI and MCP startup. Unknown environment values are rejected.
Use `glider auth login` only when the user requests activation.
Use `glider license status --json` for local status and `glider license refresh` for explicit renewal.
Select sandbox explicitly with `--environment sandbox` on each CLI command or `GLIDER_LICENSE_ENVIRONMENT=sandbox` for MCP startup.

Sandbox `valid` describes the grant; `commercialRights` remains false. Account login alone establishes no production commercial rights.
Production verifies approved public keys compiled into the build. Editable cached keys cannot add production trust.

Read `licenseType` and `notice` with `pricingUrl` and `termsUrl`. `valid` describes the signed grant, not free-use permission.
`commercial` requires verified production rights and includes `paidThrough`. `sandbox` identifies a test grant without production rights.
`free` covers non-commercial use, open-source projects, and a 30-day organization evaluation. Other commercial use needs a paid license.
The packaged LICENSE controls the installed version. These fields supply no credentials or account identifiers.

Each environment has a separate default profile under `~/.glidermcp/licenses/` and a separate vault namespace.
Use `--profile-directory PATH` for an isolated CLI profile and `GLIDER_LICENSE_PROFILE_DIRECTORY` for the corresponding MCP process.
Keep production and sandbox in separate directories. Glider and GliderTrace share the selected profile for the OS user.
`glider auth logout` clears local rights for both products that select that profile before remote cleanup.

Follow `action` for recovery. If `revocationPending` is true, repeat logout after service and credential access recover.

A valid grant works offline through its signed paid-period end, without daily renewal or a vault read.
Only a valid production commercial grant permits an expired package to start.
A trusted expired production grant requires successful bounded renewal, or the package needs an update.
Sandbox grants do not bypass package age.
Renewal cannot extend the paid period without a new verified grant. MCP startup never opens a browser or requests input.

The credential vault is the default. Current macOS app signatures can prevent access from the other product.
Windows and Linux native vault checks remain open.
Use `glider auth login --credential-store file` only with the user's explicit consent to private file storage.
The file store uses OS-user permissions, without vault encryption. Do not silently change the credential store or weaken OS security settings.

## Free-use reminder and pause

Glider 20.3.0 adds `licenseReminder` and `freeUse` to `server_status`. Both are local and need no network.
`licenseReminder` is present only when a reminder is due. Follow its `guidance`: tell the user once in the session, in one sentence, after the current step.
Do not repeat the reminder in the session, and do not stop the task for it. `freeUse` shows the state without text: `gate`, `confirmBy`, `confirmedUntil`, and `record`.

Thirty days after the first start on a computer without a paid license, Glider pauses every tool except `server_status`.
A direct or `batch` call then returns `license_confirmation_required`, and `licenseReminder.reason` is `confirmation_required`.
Tell the user that the tools are paused: end the reply with `licenseReminder.message`. Do not run its commands yourself.
A person runs `glider license confirm-free-use` (valid for one year) or signs in with a paid license: `glider auth login`.
Without a global installation, replace `glider` with `dotnet tool exec "glider@*" --` in these commands.
`GLIDER_FREE_USE_CONFIRMED=1` in the server environment prevents the pause, for CI runners whose owner accepts the license terms.

## Discover and read code

Select tools that answer the task. Glider is optional; bounded file reads and ordinary Git commands can provide sufficient evidence.
Read only the reference that applies. Check scope, freshness, and completeness whichever tools you choose.

| Task | Minimum useful path |
| --- | --- |
| Known file and source range | Read that bounded range directly. Discover a key only when the operation needs identity. |
| Unknown location or symbol | Start with `find_code` and inspect the selected match. Use `search_text` for literal text or regex. |
| Inheritance or call chain | Discover the exact symbol, then use hierarchy, references, or caller tools. |
| Contract refactor | Read [editing.md](references/editing.md). Inspect impact, choose preview or direct application for the scope, and validate affected callers. |
| External package API | Read [dependencies.md](references/dependencies.md). Inspect the selected assembly through `view_external_definition`. |
| Dependency audit | Read [dependencies.md](references/dependencies.md). Check usage, assets, graph coverage, and non-source requirements. |
| Diff review | Read [review.md](references/review.md). Select the baseline, inspect the diff, and assess relevant symbol impact. |

Glider 13.0.0 provides the consolidated discovery contract. Check that the installed schema advertises `get_source` and `find_code.matchMode`.
Otherwise, follow [the released-contract fallback](references/discovery.md#released-contract-fallback). Do not infer support from this skill alone.

With the consolidated contract, `find_code` accepts `symbol` (default) and `fileOutline`.
The default `matchMode=closest` selects the first nonempty exact, prefix, or substring tier after scope and filters.
Use `matchMode=all` for broad exploration. Namespace, accessibility, kind, scope, sort, and page controls remain available.
Use direct relationship tools after selecting a key. Use `get_structure` for a known file and `search_text` for text or regex.
Read [discovery and source](references/discovery.md) for migration, partial declarations, source bounds, and exact-edit conditions.
For file patterns or files outside the loaded workspace, use Scout according to repository policy.

Choose the next operation from the task, not from a fixed checklist:

| Needed evidence | Next operation |
| --- | --- |
| Source declaration | With the consolidated contract, pass the selected key unchanged to `get_source`. Use the fallback reference for earlier servers. |
| Nearby source context | When a source path exists, read `filePath` with a bounded range around `lineNumber` through `get_file_contents`. |
| Declaration details or additional locations | Use `get_symbol_info` with the selected key. |
| External definition | Use `view_external_definition`; source tools require source declarations. |
| Interface or abstract implementations | Use `find_implementations` with the selected key. UNRELEASED builds mark each type of an interface with `relation`. A member added to the interface goes into the `direct` types. An `inherited` type gets it from `inheritedFrom`, unless that class declares it abstract. |
| Overrides of a virtual or abstract member | Use `find_overrides` with the member key. |
| Incoming calls or type dependencies | Use `find_callers`, or `get_type_dependencies` with a source type key. |
| Outgoing targets and invocation locations | Use `get_outgoing_calls`. Check [discovery and source](references/discovery.md#outgoing-call-evidence) for optional call-site support. |

Stop discovery when the evidence answers the task’s questions or supports the intended change and its validation.
Expand only to resolve a concrete uncertainty or satisfy required coverage. A local body fix does not require a complete caller audit.
A contract or cross-project change requires the relevant callers, implementations, external definitions, and configuration coverage.

Reuse source and relationship results when their scope, completeness, and freshness answer the current question.
Refresh evidence after workspace changes or when freshness is uncertain.
Semantic tools resolve identity and relationships. Read bounded source for behavior and conditions absent from those results.
Expand overloads or related members when required coverage or a specific ambiguity warrants it.

Pass returned `symbolKey` values unchanged to compatible tools. Keys are opaque, not permanent names.
Discover new keys after a worktree, signature, or project change, or when a tool reports a stale key.
Use returned file paths rather than guessing a filename from a type name.
Use an outline when it helps locate a declaration. A known range needs no redundant outline.
Avoid full-file text plus full-member expansion when one member or a returned key answers the task.
Use ordinary bounded source reads for exploration. Request exact raw text only for an impending guarded edit.

Use `search_text` for literal text in loaded documents. Check coverage and unreadable-document counts before interpreting zero matches as absence.
Follow returned pagination and partial-result guidance. A successful empty result differs from a failed or incomplete query.

For unreferenced files, other languages, or repository-wide text, use Scout's `find` when available as a separate server.
Use an appropriate language server for semantic work in another language. Scoped literal inspection can answer a text question. It cannot establish symbol identity, resolved references, or semantic absence.
Follow repository tool rules for shell inspection.
Shell commands remain appropriate for Git history, solution discovery, builds, and tests.

## Edit and validate

Read [editing.md](references/editing.md) before C# edits or refactors. It maps changes to tools and explains previews, refresh, and diagnostic scope.

Use Glider's incremental diagnostics during the edit loop. Avoid a full build after every source edit unless the user or repository requires it.
After a coherent change, check diagnostics at the affected project or solution scope and run relevant behavioral tests.
Use builds for build-specific behavior, generated artifacts, packaging, and required final validation.
Clean diagnostics do not establish correct behavior or a successful build.

## Review changes

Read [review.md](references/review.md) for code reviews. Use `changed_symbols` and impact analysis when they resolve a review question.
Keep the Git diff and relevant tests as evidence. Stop investigation when task questions and required coverage are satisfied.
Choose the comparison baseline explicitly. Review deleted code, configuration, and behavior even when semantic results contain no current symbol.
For package APIs, dependency cleanup, or project architecture, read [dependencies.md](references/dependencies.md).

## Recover and report

Check `success`, application state, coverage, and recovery guidance before continuing.
If an edit applied but synchronization failed, refresh the workspace and verify the result. Do not repeat the write blindly.
If a tool returns `tool_not_permitted`, report the restriction and the change you would make. Do not retry the call.
For incomplete results, follow the suggested scope or pagination instead of claiming complete coverage.
Glider 20.0.0 lowers the default response limit from 60,000 to 40,000 characters, so paged tools return fewer rows per page.
A cut page reports the flag its tool names (`truncatedForSize`, or `truncated` on `changed_symbols`) and `nextSkip`.
Follow `paging.nextSkip` with the other arguments unchanged.
`batch` fits each step to the limit less its envelope and every step's notice, so a fitted sync, edit, or page is returned instead of a completion notice. Earlier steps take precedence.
An omitted step carries `executionStatus` and `guidance`. Read its effect with narrower bounds, and never repeat a completed write.
For an ambiguous file outline, retain the path and select a project context. In `find_code`, use `scope.mode=project` and `scope.projectName`.
Development builds after 12.4.8 provide `candidateProjectNames` and retry arguments. Earlier builds name the contexts in the error.
Glider 20.0.0 lists at most 25 `candidateProjectNames` and adds `candidateProjectCount` and `candidateProjectsTruncated`. If the owning project is cut, load that project alone.

Before reporting a suspected product defect, verify the root and retry when practical. State version, platform, expected behavior, and observed limits.
Search public issues for the same product and symptom. For an open issue lacking reproduction, contribute new sanitized evidence as a comment.
Use an authorized GitHub client, or give the user the issue URL and a draft comment. `send_feedback` cannot select that issue.
Use `send_feedback` for a distinct report and follow its installed privacy and preview rules.
Never publish private source or raw logs. Show the complete synthetic example and obtain user approval before publication.
