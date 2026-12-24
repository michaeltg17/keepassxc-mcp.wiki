A cross-platform MCP server + CLI that gives an AI agent a **request → approve → merge**
path into a [KeePassXC](https://keepassxc.org/) vault — entries with notes and **file
attachments** — without ever exposing the vault's master password to the agent.

The agent stages changes into a sandbox database freely; a human approves in their own
terminal; only then does anything touch the real vault.

Install prebuilt binaries from the
[Releases](https://github.com/michaeltg17/keepassxc-mcp/releases) page, or see
[Setup and Use](Setup-and-Use).

```
 agent (MCP, stdio)                    human (real terminal)
 ──────────────────                    ──────────────────────
 vault_stage_entry ──┐
 vault_list_staged   ├─► staging.kdbx ──► vault_promote ──► pending-request.json
                     │                            │
                     │                            ▼
                     │              keepassxc-mcp promote   ← the ONLY process
                     │              dry-run diff + y/N +    that ever sees the
                     │              master password (hidden) master password
                     │                            │
                     ▼                            ▼
               never merged ───────────────► keepassxc-cli merge ──► main.kdbx
                                                 verify ──► flush staging
```

All kdbx work is done by the official `keepassxc-cli` — this repo implements **no** kdbx
crypto.

Reads are a separate, strictly read-only path: a human opens `keepassxc-mcp reader`
(types the master password once), and only then may the agent see entry **paths and
metadata** via `vault_search`/`vault_get` — secret values never travel that path. Where a
value must stay hidden, it belongs in the entry's password field; see
[Reading and secret values](Reading-and-secret-values).

## Why

No password manager ships an approval queue for agent-initiated writes. Bitwarden needs
the master password to unlock even for automation; KeePassXC's browser integration
protocol can't write attachments and is URL-scoped. This tool builds the queue itself: a
staging kdbx the agent owns, a pending-request file, and a terminal approver.

## Design

One executable, two modes — on purpose. An MCP stdio server owns its stdin/stdout for
JSON-RPC and can never prompt on a terminal, so approval lives in a separate mode:

| Command                  | Who runs it  | What it does                                                        |
| ------------------------ | ------------ | ------------------------------------------------------------------- |
| `keepassxc-mcp`          | the agent    | stdio MCP server: `vault_stage_entry`, `vault_list_staged`, `vault_staged_remove`, `vault_promote`, `vault_open_approver`, `vault_reader_open/close`, `vault_search`, `vault_get`, `vault_copy_allow`, `vault_copy`, `vault_pipe_allow`, `vault_pipe`, `vault_generate`, `vault_stage_value`, `vault_rotate`, `vault_audit` |
| `keepassxc-mcp promote`  | the human    | reviews the request + a **live** `merge --dry-run` diff, confirms, types the master password |
| `keepassxc-mcp promote-window` | either | opens `promote` in a new visible terminal window (a launcher only — it pipes nothing; a human still types everything there) |
| `keepassxc-mcp reader`   | the human    | opens a main-vault **read** session: types the master password once; the agent may then read entry paths and metadata — never values, unless you allow one specific copy (clipboard) or one specific command (its standard input) in this window |
| `keepassxc-mcp reader-window` | either  | opens `reader` in a new visible terminal window (same launcher rule) |
| `keepassxc-mcp generate` | either       | generates a new secret inside keepassxc-cli and stages it — the value is never printed |
| `keepassxc-mcp stage`    | either       | `echo <value> \| keepassxc-mcp stage --label …` — pipe a service-minted value into staging without any agent seeing it |
| `keepassxc-mcp audit`    | either       | lists tracked secrets and which were ever visible to a model (no values stored) |
| `keepassxc-mcp status`   | either       | shows config (staging password redacted), staging contents, pending request, reader session, exposure summary |

`vault_promote` **never merges**. It snapshots staging (entries + per-attachment
sha256/size) into `pending-request.json`. The real merge diff against the main vault can
only be computed by a process that can unlock the main vault — that is the approver, not
the agent. So the diff is computed live, at approval time, and shown before anything is
written. This is strictly stronger than a pre-stored diff: it can't be faked by the agent
and it reflects any edits made to the main vault in the meantime.

## Pages

- [Setup and Use](Setup-and-Use) — build, `config.json`, OpenCode registration, `status`
- [Promoting staged changes](Promoting-staged-changes) — the human approver flow
- [Reading and secret values](Reading-and-secret-values) — reader session, the two value channels (a paste to your clipboard, a command's standard input), generate/stage/rotate, the password-field rule
- [Several agent sessions at once](Several-agent-sessions) — one staging file and one audit list shared by several chats: what is claimed, what is never blocked, and what a refusal says
- [Console output](Console-output) — how the terminal renders (one style), and why piped output stays plain text
- [Security model](https://github.com/michaeltg17/keepassxc-mcp/blob/main/SECURITY.md) — the honest version, invariants, non-protections
- [keepassxc-cli notes](keepassxc-cli-notes) — behaviors verified against KeePassXC 2.7.x
- [Tests and CI](Tests-and-CI) — integration-only strategy, Windows+Linux gate, macOS advisory
- [Out of scope (v1)](Out-of-scope)

No license is attached to this repository. Add one before reusing the code.
