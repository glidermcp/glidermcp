# Package and project review

## External definitions

Use `view_external_definition` for a referenced package's API instead of guessing. Verify the selected assembly and version.
A reference assembly has declarations without implementation. Do not treat missing bodies as actual behavior.

## Package usage

Use `find_package_usages` for a NuGet package ID, and `find_external_dependency_usages` for an assembly name. The two names can differ.
Set `view` to `projects` on either tool to learn which projects reference it. The default view gives source locations.
`usedInCode=null` means unknown, not unused.
In the default view, an ambiguous package version needs `packageVersion`, and an ambiguous assembly name needs one returned `referenceIdentity`.

Check `assetsCoverage.complete` before you accept absence. Missing or unreadable restore assets give `packagePresence: unknown`.
Restore with the intended configuration when authorized, then `reload` and retry.

Zero code usages make a package a cleanup candidate only. Check build targets, analyzers, generators, runtime assets, reflection, and configuration before removal.
`find_package_consolidation_candidates` finds version drift, not unused packages. Align versions with `consolidate_package_version` only when requested.

## Package audit

For a dependency matrix, fix the packages, projects, target frameworks, configurations, and runtime identifiers first. Then use `find_package_usages.audit`:

```json
{
  "audit": {
    "packageIds": ["Example.Widget"],
    "contexts": [{
      "projectPath": "src/App/App.csproj",
      "targetFramework": "net10.0",
      "configuration": "Release",
      "runtimeIdentifier": ""
    }],
    "evaluateProjects": true
  }
}
```

Without `contexts`, the audit discovers them; check `contextDiscoveryComplete`. Follow `continuation` unchanged until it is null.
Counts, completeness flags, and `pageComplete` describe the current window, not the whole audit.
A passive audit (`evaluateProjects=false`) cannot confirm selected inputs or absence. Use exact contexts with `evaluateProjects=true`.
Compare each requested context with `evaluatedContext` and `restoreCorrespondence`.

Report every requested cell as `direct`, `transitive`, `absent`, or `unknown`, with its evidence. A missing row is not evidence of absence.
`evaluatedDeclaration` is a manifest fact, not proof of resolution. `availableAssets` and `targetAssets` come from restore; `selectedInputs` are evaluated inputs.
`execution` stays unknown: selection does not prove that a compiler, analyzer, or runtime used an asset.
Report these limits instead of repeating the audit.

## Type and project references

`get_type_dependencies` omits method-body usages. Inspect bodies when the task needs implementation dependencies.

`get_project_graph` covers only the loaded workspace; an absent project can be outside it. Shared project names appear as `Name@path`; pass that reference as `projectName`.
An unknown name returns the 25 closest names. `server_status` with `includeProjects` pages all of them.

`find_unused_project_references` tests each `ProjectReference` separately, in memory, by compiler errors. Removing several together can invalidate the results.
A reference can still be needed for runtime loading or build order. A project without incoming references can be an executable, a test project, a tool, or a published library.

A review does not authorize removal. After an authorized one, restore, `reload`, and validate the affected target frameworks and packaging.
