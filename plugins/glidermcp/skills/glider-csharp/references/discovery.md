# Discovery and source

## Deferred tools

A client can omit connected Glider tools from its initial list. A missing name does not mean that the server is unavailable.
Use the client's tool search. In Codex code mode, list names first, then inspect only the needed definition:

```javascript
text(ALL_TOOLS.filter(tool => tool.name.startsWith("mcp__glider__")).map(tool => tool.name));
text(ALL_TOOLS.find(tool => tool.name === "mcp__glider__find_code"));
```

Full catalog output repeats the server instructions for each tool.

## Select a symbol or file

`matchMode=closest` returns the first nonempty exact, prefix, or substring tier, so it does not guarantee an exact match. Use `matchMode=all` for broad exploration.
A name match does not identify an overload; inspect the candidates.
Check `coverage.complete` and `skippedProjects` before you treat zero matches as absence.

`intent=fileOutline` accepts an exact path, a loaded C# filename, or a symbol name, without symbol filters or external scope.
For a known file, use `get_structure`. A linked file can require a project context.
An ambiguous outline lists at most 25 `candidateProjectNames`. If the owning project is cut, load that project alone.

## Read source

`get_source` returns at most 200 lines and 20000 characters per part by default; zero removes a bound.
Declaration pages and source completeness are separate: follow `paging.nextSkip` for more parts, and check `sourceComplete` for a cut part.
Partial members include every part. `filePath` selects one file.

For a guarded full-declaration edit, require `sourceComplete=true`, zero context, `bodyOnly=false`, and equal declaration and content spans.
For `replace_member`, also compare the result with `get_symbol_info.replacementSpans`: a shared-field key returns one `VariableDeclarator`, not the full field.

## Outgoing-call evidence

`definition.symbolKey` is the key for source tools. A null definition means that no source declaration is available.
Local callables have no key; use their coordinates.

Set `includeCallSites=true` when invocation locations matter. Each target pages its sites separately with `callSiteSkip` and `callSiteTake`.
Sites locate syntax. Read source for branch conditions and behavior.
Timeouts, unresolved invocations, and a limit of 250 analyzed methods can cut the collection. Check `collectionCoverage.complete`; paging cannot repair an incomplete collection.
