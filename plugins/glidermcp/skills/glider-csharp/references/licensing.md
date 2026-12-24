# License status and recovery

`server_status` returns a sanitized `license` object from local state, without a network request.
Never request or publish credentials, complete grants, or profile contents.

## Read the status

- `free` covers non-commercial use, open-source projects, and a 30-day organization evaluation. Other commercial use needs a paid license.
- `commercial` requires verified production rights and includes `paidThrough`.
- `sandbox` is a test grant. It can be `valid` while `commercialRights` remains false.

`valid` describes the signed grant, not permission for free use. The packaged LICENSE controls the installed version.
Follow `action` for recovery. `freeUse` shows the state of the free-use confirmation.

## Free-use pause

Thirty days after the first start on a computer without a paid license, every tool except `server_status` pauses.
A person, not the agent, runs `glider license confirm-free-use` (valid for one year) or `glider auth login`.
Without a global installation, replace `glider` with `dotnet tool exec "glider@*" --`.
`GLIDER_FREE_USE_CONFIRMED=1` prevents the pause on CI runners whose owner accepts the license terms.

## Activate and renew

Use `glider auth login` only when the user requests activation. It needs a paid account and an assigned developer seat.
Use `glider license status --json` for local status and `glider license refresh` for explicit renewal.
A valid grant works offline through its paid period. An expired production grant needs a successful renewal, or the package needs an update.
MCP startup never opens a browser or requests input.

`glider auth logout` clears local rights for Glider and GliderTrace when both use the selected profile.
If `revocationPending` is true, repeat it after service and credential access recover.

## Environments and storage

Production is the default. Select sandbox with `--environment sandbox` on each CLI command, or `GLIDER_LICENSE_ENVIRONMENT=sandbox` for MCP startup.
Each environment has its own profile under `~/.glidermcp/licenses/`. Override it with `--profile-directory PATH` or `GLIDER_LICENSE_PROFILE_DIRECTORY`.

The credential vault is the default. On macOS, app signatures can block access from the other product.
Use `glider auth login --credential-store file` only with explicit user consent: the file has OS-user permissions and no vault encryption.
Do not weaken OS security settings.
