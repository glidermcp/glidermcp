---
name: glider-trace-runtime
description: Use GliderTrace to analyze .NET logs and runtime exceptions, run builds and tests, and inspect captured evidence.
---

# GliderTrace runtime evidence

Discover tools by name. Inspect only the selected tool's arguments. In Code Mode, print its declaration when available.
If the client exposes only a full schema, inspect that schema. The call shapes below cover common paths.
Read a reference only when a specific question remains.

## Establish the workspace

Call `trace_status` once before the investigation. Compare its trusted roots with the intended checkout.
A shell directory change does not retarget the server. Relative paths use its primary root.
Use an absolute target under a trusted root. Additional workspace trust requires explicit user intent and server support.
Coordinate shared roots and sessions with other agents. Recheck status after a restart or suspected scope mismatch.

Start with empty status arguments. Request `includeDetails: true` to investigate a policy or capability problem.
Request `includeEnvironment: true` when a missing executable or runner availability could explain a failure.
Servers before 3.0.0 return full status and reject `includeDetails`.
Read [prerequisites](references/prerequisites.md) for dependencies, or [licensing](references/licensing.md) for activation and expiry recovery.

## Select the task path

| Task | Minimum useful path |
| --- | --- |
| Existing .NET log | Import once with `trace_import_artifacts`. Use `trace_exceptions` for groups, counts, and sampled stacks. |
| Live exception diagnosis | Read [capture](references/capture.md). Select a fresh process identity, capture a bounded interval, and inspect `trace_exceptions`. |
| A particular exception or chain | Use `trace_query_events` with `kinds: ["exception"]`. Follow `nextCursor` with the same filters. |
| INFO outcomes, retries, or correlations | `trace_query_log {sessionId, sourceId, text?, startLine?, limitLines?}`; `sourceId` is a text event's source ID or a registered log artifact URI. Follow `nextStartLine` with the same source and filter. |
| Run .NET tests | Use `trace_run_tests`, not `trace_run`. Prebuilt assembly: `{runner: "vstest", assemblies: ["<abs>.dll"], testCaseFilter?}`. Project: `{targetPath: "<abs>.csproj", configuration, filter?, noBuild?}`. Exact tests: add `tests: ["<FullyQualifiedName>"]` instead of a filter (3.2.0+; dotnet-test needs VSTest mode). It stores TRX, verdict, counts, and `testFailure` records; do not add loggers. Query failures with `trace_query_events {sessionId, kinds: ["testFailure"]}`. |
| Restore, build, or custom command | Read [execution](references/execution.md). Preserve the repository's target, arguments, and configuration. |
| Live CoreCLR CPU hotspot or call path | Select the original process with `trace_list_processes`. Attach with its fresh target identity for the requested interval. Inspect `trace_hotspots` on that session. |
| Other captures or artifact imports | Read [capture](references/capture.md) for dependencies, acknowledgments, target identity, and analysis limits. |
| Stored sessions, comparisons, or source correlation | Read [evidence](references/evidence.md) for detail recovery, provenance, and comparison limits. |

Keep the returned `sessionId`. Record the source revision, target, configuration, filters, and workload needed to interpret the result.
For CPU evidence, read the returned frame order, caller links, leaf counts, sample denominator, and `cpuCoverage`.
Use a complete matching path when it answers the question. Samples describe retained stacks, not exact CPU time.
For a missing path or partial coverage, consult [CPU hotspots and call paths](references/evidence.md#interpret-cpu-hotspots-and-call-paths).
GliderTrace 2.0.1 adds runtime throw analysis, `sampleLimit`, and `trace_query_log`. Check schemas and returned fields on older servers.
Omitted event `kinds` includes all kinds; an initial page can contain process or artifact metadata instead of exceptions.

## Interpret the evidence and stop when sufficient

`success` describes the call. Read execution `status`, `exitCode`, and test verdicts separately.
Read warnings, `coverage.capture`, and `coverage.analysis`. Missing analysis records or null counts mean unknown, not zero.
Complete analysis covers supported events in the retained artifact. It establishes neither complete process history nor catch or unhandled status.
A throw alone proves no termination or inner-exception relationship. Text positions establish no original runtime timestamp or binary/source identity.

A summary already supplies group counts, sampled stored stacks, and coverage. Reuse it when those facts answer the task.
Conclude when the evidence supports the diagnosis, target identity, relevant call path, and stated limits.
Use filtered detail or pagination for a specific omitted fact. Follow any `outputLimit` read-only recovery call.
Do not repeat a command or capture to recover omitted response text.

A test run with `testCountStatus: "exact"` already supplies totals, executed and abnormal counts, and `testResults` names.
A complete `testOutputSignals`, the `runnerOutput` streams, and `failureSources` supply warnings, runner errors, and the failing source lines.
Do not reopen TRX, stdout, stderr, or the test source only to repeat those facts.
GliderTrace 3.3.0 adds `command`, `effectiveFilter`, and `rerunFilters`, so `session.json` is not needed for the runner arguments or filter.
It adds `testOutputInfo` and per-message `positions`, so stdout and stderr are not needed for INFO lines or a signal's location.
Pass a position as `trace_query_log` `startLine`, with that stream's log artifact as `sourceId`.
It adds test host, adapter, and target framework fields; [execution](references/execution.md#interpret-test-results) explains their unknown values.
`failureSources` reads the current file after the run. From 3.3.0, `pdbChecksum: "match"` ties that file to the PDB of an assembly on disk; it does not prove which binary the test host loaded.
`mismatch` means the lines may not be the code that ran. `unknown` gives `pdbChecksumReason` and is not a mismatch. Do not read PDB bytes to repeat this check.
Before 3.3.0, nothing ties the excerpt to the tested binary.

Use raw fallback for a concrete unresolved question, contradiction, or relevant partial, unavailable, or unsupported analysis.
First verify that the reader supports the event kinds or fields needed to resolve that gap.
A throw-only reader cannot answer whether exceptions were caught or supply catch or termination events.
An explicit request for independent verification still requires that verification.
Consult [evidence](references/evidence.md) when the returned counts, provenance, or fallback limits need clarification.

Raw logs, traces, and dumps can contain private data. Local access or export does not authorize publication.
