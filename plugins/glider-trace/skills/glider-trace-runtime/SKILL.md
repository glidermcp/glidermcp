---
name: glider-trace-runtime
description: Use GliderTrace to analyze .NET logs and runtime exceptions, run builds and tests, and inspect captured evidence.
---

# GliderTrace runtime evidence

Discover tools by name and inspect only the selected tool's arguments. In Code Mode, a tool description holds the tool's own text, a copy of the server instructions from `GliderTrace stores local` on, and the declaration after `exec tool declaration:`. Skip the copy.
The call shapes below cover common paths. Read a reference only when a specific question remains.

## Establish the workspace

Call `trace_status` once with empty arguments and compare its active root with the intended checkout. Relative paths use the active root.
If it differs, call `trace_load_workspace`; a shell directory change does not switch it. All clients of one server share the active root.
Trust a new root only on explicit user intent.
Use `includeDetails: true` for a policy problem and `includeEnvironment: true` for runner availability.
Read [prerequisites](references/prerequisites.md) for dependencies, or [licensing](references/licensing.md) for activation and expiry recovery.

## Select the task path

| Task | Minimum useful path |
| --- | --- |
| Existing .NET log | Import once with `trace_import_artifacts`. Use `trace_exceptions` for groups, counts, and sampled stacks. |
| Live exception diagnosis | Read [capture](references/capture.md). Select a fresh process identity, capture a bounded interval, and inspect `trace_exceptions`. |
| A particular exception or chain | `trace_query_events` with `kinds: ["exception"]`. Follow `nextCursor` with the same filters. |
| INFO outcomes, retries, or correlations | `trace_query_log {sessionId, sourceId, text?, startLine?, limitLines?}`; `sourceId` is a text event's source ID or a registered log artifact URI. Follow `nextStartLine` with the same source and filter. |
| Run .NET tests | `trace_run_tests`, not `trace_run`. Prebuilt assembly: `{runner: "vstest", assemblies: ["<abs>.dll"], testCaseFilter?}`. Project: `{targetPath: "<abs>.csproj", configuration, filter?, noBuild?}`. Exact tests: `tests: ["<FullyQualifiedName>"]` instead of a filter (dotnet-test needs VSTest mode). It stores TRX, verdict, counts, and `testFailure` records; do not add loggers. Query failures with `trace_query_events {sessionId, kinds: ["testFailure"]}`. |
| Restore, build, or custom command | Read [execution](references/execution.md). Preserve the repository's target, arguments, and configuration. |
| Live CoreCLR CPU hotspot or call path | Select the original process with `trace_list_processes`, attach with its fresh target identity for the requested interval, and inspect `trace_hotspots`. |
| Other captures or artifact imports | Read [capture](references/capture.md). |
| Stored sessions, comparisons, or source correlation | Read [evidence](references/evidence.md). |

Keep the returned `sessionId`. Record the source revision, target, configuration, filters, and workload needed to interpret the result.
Omitted event `kinds` includes all kinds; an initial page can contain process or artifact metadata instead of exceptions.
CPU samples describe retained stacks, not exact CPU time. Read frame order, caller links, leaf counts, the sample denominator, and `cpuCoverage`; for a missing path or partial coverage, read [CPU hotspots](references/evidence.md#interpret-cpu-hotspots-and-call-paths).

## Interpret the evidence and stop when sufficient

`success` describes the call; execution `status`, `exitCode`, and test verdicts describe the run. Read warnings and `coverage`: null counts mean unknown, not zero.
Analysis covers the retained artifact, not the whole process history. A throw alone proves no catch, termination, or inner-exception relationship.
Reuse summaries. For an omitted fact, use filters, pagination, or `outputLimit` recovery; never repeat a command or capture to recover text.
Conclude when the evidence supports the diagnosis, target identity, and stated limits.

A test run with `testCountStatus: "exact"` supplies totals and `testResults` names; `testOutputSignals`, `runnerOutput`, and `failureSources` give warnings, runner errors, and failing source lines.
It also gives the runner command, filters, INFO summaries, stream positions, and host, adapter, framework, and PDB checksum fields.
Do not reopen TRX, stdout, stderr, `session.json`, sources, or PDBs to repeat them; [execution](references/execution.md#interpret-test-results) explains each field.

Use raw fallback only for a concrete unresolved question, a contradiction, relevant partial analysis, or a requested independent check, with a reader that supports the needed event kinds.
Read [evidence](references/evidence.md) for counts, provenance, and fallback limits.
Raw logs, traces, and dumps can contain private data. Local access or export does not authorize publication.
