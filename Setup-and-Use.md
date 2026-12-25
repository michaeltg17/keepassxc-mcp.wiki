## Install

The only hard prerequisite is **keepassxc-cli** (KeePassXC ≥ 2.7.x — on Ubuntu the
`keepassxc` package ships `/usr/bin/keepassxc-cli`, on Windows it ships with the
KeePassXC installer). It does all kdbx work; this tool deliberately never bundles it.

### From GitHub Releases (no .NET needed)

[Releases](https://github.com/michaeltg17/keepassxc-mcp/releases) carry self-contained
single-file binaries for `win-x64`, `win-arm64`, `linux-x64`, `linux-arm64`, `osx-x64`
and `osx-arm64`. Grab the archive for your platform, or let the install script do it —
it picks the right asset from the latest release, verifies it against `SHA256SUMS.txt`,
and puts the binary on your PATH:

```sh
curl -fsSL https://raw.githubusercontent.com/michaeltg17/keepassxc-mcp/main/install.sh | bash
```

```powershell
irm https://raw.githubusercontent.com/michaeltg17/keepassxc-mcp/main/install.ps1 | iex
```

`install.sh` installs to `~/.local/bin` (override with `PREFIX=/usr/local`);
`install.ps1` installs to `%LOCALAPPDATA%\Programs\keepassxc-mcp` and adds it to your
user PATH. After either, `keepassxc-mcp status` should run.

The commands above always pick the latest **stable** release. To verify a pre-release
(beta) build on purpose, set `KEEPASSXC_MCP_PRERELEASE=1` in the environment before
running them — nothing else changes.

### Build from source

Needs **.NET 11** — the exact SDK version is pinned in `global.json`, so `dotnet` asks for that one
and says so clearly if your machine does not have it.

```sh
git clone https://github.com/michaeltg17/keepassxc-mcp
cd keepassxc-mcp
dotnet build -c Release
# binary: src/KeePassXC.MCP/bin/Release/net11.0/keepassxc-mcp(.exe)
```

## Config

`%APPDATA%\keepassxc-mcp\config.json` on Windows, `~/.config/keepassxc-mcp/config.json`
on Linux/macOS (or set `KEEPASSXC_MCP_CONFIG` to the file or its directory):

```json
{
  "mainVaultPath": "/vaults/passwords.kdbx",
  "mainKeyfilePath": null,
  "stagingVaultPath": "/vaults/staging.kdbx",
  "stagingPassword": "any-string-kdbx-requires-a-password",
  "keepassxcCliPath": "keepassxc-cli",
  "allowAgentApproverWindow": true,
  "readerIdleMinutes": 10
}
```

- `mainKeyfilePath` is optional: `null`/absent → password-only main vault; set → both
  keyfile and password are supplied in a single keepassxc-cli call.
- `stagingPassword` is format-mandatory (a kdbx cannot have no credentials). It is **not
  a security boundary** — see the [security model](https://github.com/michaeltg17/keepassxc-mcp/blob/main/SECURITY.md).
- `allowAgentApproverWindow` (default true): lets the agent open the approver **window**
  (`vault_open_approver` / `promote-window`) after you agree in chat. Set false for
  strict human-launch mode — the human must always type `keepassxc-mcp promote`.
- `readerIdleMinutes` (default 10, allowed **1–240**): how long a reader **window** waits for the
  next read before it closes itself and lets the main-vault password go. It is a setting because that
  is the lifetime of a process holding your main vault unlocked, and because the window's banner and
  `status` print the number — what is advertised is what runs. Outside 1–240 the config is
  **refused**, never quietly clamped: a corrected number would be a number you never wrote.
- The console has one rendering and no setting for it. Piped output is always plain text
  regardless. See [Console output](Console-output).
- The main vault password is *not a config field*. It never exists in config, on disk,
  or anywhere the agent process can read it.

⚠ **Keep `config.json` and the kdbx files out of any VCS-tracked or file-sync folder.**
Both default locations above are outside your home *documents*; pick paths accordingly.

The staging database is created automatically on first use; it is flushed (deleted and
re-created) after every successful promote.

Check everything:

```sh
keepassxc-mcp status   # config, app version + keepassxc-cli version, staging contents and which
                       # session is writing them right now, pending request, reader session,
                       # exposure summary
keepassxc-mcp --version
```

Several chats at once is normal — every OpenCode session with this server registered is its own
`keepassxc-mcp` process over one config. What happens when two of them write the same thing is
[Several agent sessions at once](Several-agent-sessions).

## Registering with MCP clients

MCP clients that support per-tool approval should gate these tools — chat consent plus
the terminal password prompt are two independent gates.

**OpenCode** (`opencode.jsonc`; tools are named `<server>_<tool>`, and Code Mode groups
them under the normalized server name):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "keepassxc": {
        "type": "local",
        "command": ["/path/to/keepassxc-mcp"],
        "environment": { "KEEPASSXC_MCP_CONFIG": "/path/to/config.json" }
      }
    }
  }
}
```

Use OpenCode's permissions to gate the tools (per `action` patterns matching
`keepassxc_*`) if you want the client — not just the terminal — to confirm before the
agent can stage or request promotion.

Or from the CLI:

```sh
opencode mcp add keepassxc --global --env KEEPASSXC_MCP_CONFIG=/path/to/config.json -- /path/to/keepassxc-mcp
opencode mcp list
```
