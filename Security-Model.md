The design goal is one sentence: **the agent may write to a sandbox; only a human holding
the main vault password may write to the vault.** The canonical copy of this document
lives in the repo as
[SECURITY.md](https://github.com/michaeltg17/keepassxc-mcp/blob/main/SECURITY.md).

## Invariants enforced in code

1. **The main vault password never exists in config, on disk, or in any process the agent
   can reach.** It is read interactively (masked `Console.ReadKey` loop) in `promote`
   mode only, and goes straight into keepassxc-cli's stdin. Never returned, never logged.
   The invariant is about who **types**, not about who launches the window (see below).
2. **The MCP server process cannot merge.** No tool unlocks the main vault; the merge diff
   is computed by the approver at approval time, so the agent cannot fake it.
3. **Config-only vault paths.** No tool accepts a database path argument; agents cannot
   point the tools at arbitrary kdbx files.
4. **Passwords travel via stdin only** — never argv (visible to process lists). Processes
   launch with argv arrays, never shell strings.
5. **Staging is flushed after every successful merge** — no stale re-merges, no
   merge-history bloat.
6. **Redaction filter** on agent-facing exception/log text for config-known secrets.
7. **Post-merge verification**: every promoted entry/attachment is re-read from the main
   vault and hash-compared against the request.
8. **Stale-mtime warning** before merging, if the vault changed outside this flow.

## The approver window: launches vs types

By default the agent may call `vault_open_approver` (after asking you in chat first) to
pop `promote` in a new visible terminal window — the launcher pipes no data, the window
prints its exe path + sha256 and waits for your Enter before prompting anything. What
weakens: the human no longer solely controls *when* a credential prompt can appear — a
steered agent could pop windows; you must still type `y` + the password, and should
verify the banner path. Set `"allowAgentApproverWindow": false` to restore strict
human-launch mode. Full wording in SECURITY.md.

## What agents CAN do

- Create/edit entries (title, notes) and import attachments **into `staging.kdbx` only**.
- List everything staged with per-attachment name/size/sha256 from the staging database.
- Write `pending-request.json` describing staged intent.
- Open the approver's terminal window (`vault_open_approver`, if enabled) — never complete
  it: `y` and the password are keyboard input to another process's console.

## What agents CANNOT do

- Read or write the main vault; merge, promote, or delete anything in it.
- Target vaults other than the configured ones.
- Persist anything to the vault without an explicit `y` + master password from a human at
  a terminal.

## What this does NOT protect against (read this)

- **Staging is not a confidentiality boundary.** `stagingPassword` lives in config and
  `staging.kdbx` is readable by the same OS user. The password exists because kdbx
  format-mandates one and the file should stay encrypted if copied. Treat staged content
  as already-public at that trust level.
- **Your main vault must have a master password** (keyfile optional on top). A keyfile-only
  vault is agent-readable, since the agent runs as your OS user.
- A compromised terminal, or approving without reading the dry-run diff, defeats the
  human gate by definition.
- keepassxc-cli bugs, kdbx format weaknesses, OS-level credential theft: out of scope.

Report vulnerabilities via a
[GitHub security advisory](https://github.com/michaeltg17/keepassxc-mcp/security/advisories/new)
rather than a public issue.
