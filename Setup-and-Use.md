## Build

Prerequisites: **.NET 10** (to build) and **keepassxc-cli** (KeePassXC ≥ 2.7.x — on
Ubuntu the `keepassxc` package ships `/usr/bin/keepassxc-cli`).

```sh
git clone https://github.com/michaeltg17/keepassxc-mcp
cd keepassxc-mcp
dotnet build -c Release
# binary: src/KeePassxcMcp/bin/Release/net10.0/keepassxc-mcp(.exe)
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
  "keepassxcCliPath": "keepassxc-cli"
}
```

- `mainKeyfilePath` is optional: `null`/absent → password-only main vault; set → both
  keyfile and password are supplied in a single keepassxc-cli call.
- `stagingPassword` is format-mandatory (a kdbx cannot have no credentials). It is **not
  a security boundary** — see the [security model](Security-Model).
- The main vault password is *not a config field*. It never exists in config, on disk,
  or anywhere the agent process can read it.

⚠ **Keep `config.json` and the kdbx files out of any VCS-tracked or file-sync folder.**
Both default locations above are outside your home *documents*; pick paths accordingly.

The staging database is created automatically on first use; it is flushed (deleted and
re-created) after every successful promote.

Check everything:

```sh
keepassxc-mcp status
```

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
