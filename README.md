# GliderMCP

Local tools for coding agents. Start with **Glider**: it loads your C#/.NET solution with the .NET compiler and answers the questions of your agent through MCP.

[Website](https://glidermcp.com) · [Documentation](https://glidermcp.com/docs) · [Security](https://glidermcp.com/security) · [Report a problem](https://github.com/glidermcp/glidermcp/issues/new/choose)

## Choose a product

| Product and installation | What it does |
| --- | --- |
| [**Glider**](https://glidermcp.com/docs/glider/installation) | C#/.NET navigation, diagnostics, analysis, edits, and refactors |
| [**Keep**](https://github.com/glidermcp/keep#setup) | Shared local documents and project knowledge |
| [**GliderTrace**](https://glidermcp.com/docs/glider-trace/installation) | Command execution, tests, and .NET runtime evidence |
| [**TGlider**](https://github.com/glidermcp/tglider) (frozen) | TypeScript and JavaScript navigation, analysis, and edits |
| [**JGlider**](https://github.com/glidermcp/jglider) (frozen) | Read-only Java source and compiler evidence |
| [**Scout**](https://github.com/glidermcp/scout) (frozen) | Repository search |

Frozen products get no further releases, fixes, or support. Their last versions keep working, and their source is public under MIT.

Each product connects independently to your MCP client. Choose its installation guide for requirements, connection instructions, and verification.

## Plugins and skills

This repository provides plugins for Claude Code and Codex:

- [Glider plugin](plugins/glidermcp/README.md)
- [TGlider plugin](plugins/tglider/README.md) (frozen)
- [Scout plugin](plugins/scout/README.md) (frozen)
- [JGlider plugin](plugins/jglider/README.md) (frozen)
- [Keep skill-only plugin](plugins/keep/README.md)
- [GliderTrace plugin](plugins/glider-trace/README.md)

We recommend the skill for each product you use. Server plugins bundle skills with their MCP connection.
Glider and GliderTrace need no plugin or separate skill in clients that support [MCP skills](https://modelcontextprotocol.io/extensions/skills/overview), such as Claude Code: their servers deliver the skills.
The Keep plugin supplies only a skill; connect one shared Keep HTTP server separately.
Glider and GliderTrace plugins require the .NET 10 SDK and NuGet access. They select the latest stable package at each server start.
TGlider and Scout plugins use `npx` with `@latest`; a global installation is optional.
JGlider uses `npx -y --ignore-scripts jglider@next` and requires Node.js 24+ and JDK 21+.
TGlider requires Node.js 24+; Scout requires Node.js 18+ and npm optional dependencies.

To install the Glider plugin, use your chosen client:

**Claude Code**

```bash
claude plugin marketplace add glidermcp/glidermcp
claude plugin install glidermcp@glidermcp
```

**Codex CLI**

```bash
codex plugin marketplace add glidermcp/glidermcp
codex plugin add glidermcp@glidermcp
```

Start a new Codex session after installation. See the [Codex plugin guide](https://learn.chatgpt.com/docs/plugins) for details.
For another product, replace the plugin name before `@` with `tglider`, `scout`, `glider-trace`, `jglider`, or `keep`.

Restart the MCP server to select an updated .NET package. A running process keeps its current version.
For Glider, we recommend [project preload](install/README.md#templates-and-project-preload) with an explicit solution path.

For an existing manual MCP connection, install [only the skill](install/README.md#install-skills-without-duplicate-servers) to keep your configuration.
Use the [migration instructions](install/README.md#migrate-an-existing-net-connection) to replace an older global .NET launcher.
Choose one connection per product; remove or disable a manual entry before enabling its server plugin.
Keep is the exception: retain your existing HTTP connection because its skill-only plugin registers no server.

For substantial Claude Code tasks, use the bundled [C# specialist](plugins/glidermcp/README.md#claude-code-specialist)
and [runtime verifier](plugins/glider-trace/README.md#claude-code-specialist).
The [TypeScript specialist](plugins/tglider/README.md#claude-code-specialist) and [Java specialist](plugins/jglider/README.md#claude-code-specialist) provide the same focused workflow.
These agents give the work explicit product guidance. Small tasks can use the skills directly.

## Limits for companies

Glider and GliderTrace can run with read access only, with a chosen set of tools, offline, and with a call log on the computer. An administrator can set the limits for a computer in a policy file. For CI and computers without a network, an organization with a paid plan can use [a license file](https://glidermcp.com/docs/glider/guides/license#license-file).
These limits apply only to the tools of these two servers. They do not limit the shell or the edit tools of your agent.
The project files of a solution can run code when a server loads it. See [what the servers read, run, and send](https://glidermcp.com/security).

## Price and support

Glider and GliderTrace are free for open-source projects and for non-commercial use. At work, you can try them for 30 days. After that, a subscription costs $10 a month or $100 a year per developer. One subscription covers both products.
Keep is free for commercial use until its plans go on sale.
Each Glider and GliderTrace package expires 90 days after its release. Update before expiry. The last versions of the frozen products are under MIT and have no expiry date. See [pricing and license terms](https://glidermcp.com/pricing).

Subscribers get support by email at [support@glidermcp.com](mailto:support@glidermcp.com). We answer in 2 business days.
Do not send private code to the public issue tracker; use the support address.

## Data and privacy

Servers process code locally. Your MCP client controls what returned content reaches its model provider.
Glider and GliderTrace send usage telemetry by default. `--no-telemetry` or `DO_NOT_TRACK=1` turns it off.
See [privacy and telemetry](https://glidermcp.com/privacy) for product data policies and controls.
Report a vulnerability to [security@glidermcp.com](mailto:security@glidermcp.com), not in a public issue.

## Issues and contributions

[Open an issue](https://github.com/glidermcp/glidermcp/issues/new/choose) and select the affected product or website.
Documentation corrections, configuration fixes, and feature requests are welcome. See [contribution guidance](CONTRIBUTING.md).

This repository contains public support resources, plugins, and configuration templates. It does not contain the product server implementations.
Its [MIT license](LICENSE) covers this repository's assets. Product packages have their own license terms.
