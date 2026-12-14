The write path ([promoting](Promoting-staged-changes)) keeps the master password away
from the agent by making a human type it. The read path follows the same rule, plus one
field convention that decides what "a secret" means.

## Where secrets live: the password field

The whole kdbx file is encrypted at rest — but once *anything* can read the entry, the
question is what reaches the agent. This tool's contract is deliberate:

> **The entry's password field is the secret.** Everything else — paths, titles,
> usernames, URLs, notes — is a label, visible to the agent by design. Attachment
> contents are never fetched by any tool (only name/size/sha256 for integrity
> receipts). So: **a value you want kept from the agent belongs in the password
> field; anything you write into notes the agent can read.**

`vault_get` shows the password line as `PROTECTED` and never includes the value;
generation and ingest receipts show length + sha256 fingerprint, never the value. The
full table with the honest caveats is in
[SECURITY.md](https://github.com/michaeltg17/keepassxc-mcp/blob/main/SECURITY.md)
("Field visibility").

## Reading the main vault: the reader session

By default the agent cannot read the main vault at all — not even names. A **reader
session** is what a human opens to allow metadata-only reads:

```sh
keepassxc-mcp reader     # in a real terminal; or ask the agent to call vault_reader_open
```

It prints an identity banner (its own path + sha256 — verify before typing), waits for
your Enter, then asks for the master password once (hidden, 3 attempts). The password
lives only in that separate process; commands and results travel as files, never through
the agent's server. While it is open the agent may use:

- `vault_search <term>` → matching entry **paths only**
- `vault_get <path>` → title/username/URL/UUID/notes/attachment names — no password
- `vault_copy <path>` → puts that entry's **password on your clipboard** for ~10 s so it can be
  pasted; see the next section

The session closes with Ctrl+C in its window (in a *real* terminal — embedded terminal
panes in agent apps may not deliver the interrupt), when the agent calls
`vault_reader_close`, after 10 idle minutes, or when the agent's server exits. It can
never write anything to the vault: reads never bypass the approval gate. The close summary
counts what the session did: `vault writes : 0`, `clipboard copies : N`.

## Getting a value out for a paste: `vault_copy`

Sometimes the task is not "tell me the secret" but "log in". `vault_copy <path>` is the flow for
that: the reader asks keepassxc-cli to put the entry's password on **your desktop clipboard**, and
keepassxc-cli clears it again ~10 seconds later. The value is written inside keepassxc-cli's own
process — it never enters the agent's server, the reader's protocol files, or the tool result.

What you will see:

- the tool answers with the path and the deadline, never the value;
- the **reader window** logs each copy and each expiry with timestamps
  (`clipboard copy : Network/router-admin → your clipboard (clears in 10 s)` …
  `clipboard clear: … — the 10 s timer ended`), so you can tell whether a paste landed in time;
- a second copy right after the first takes over the timer — the newer value is the one that
  survives, then clears on its own.

**The clipboard is write-only.** The agent may use it to *paste* (a Ctrl+V keystroke into a masked
field), and must not read it back — not with a vault tool, not with a shell command, not even if
you ask. There is deliberately no tool that reads the clipboard, and that is not shyness: a
clipboard read would put a password in the model's context with no provenance record and no
rotation prompt, which is the one guarantee this tool exists to keep. If a task genuinely needs
the value itself, the agent should say so and ask you — the sanctioned path for that is a
`reveal`-style read that tags the entry `seen-by-model`, and it is not built yet.

This opens no new trust boundary: you typed the master key into a window the agent cannot read, and
the value lands on the same clipboard a manual Ctrl+C in the KeePassXC desktop app would use. What
differs is that it clears itself, and every copy is logged. The agent also will not paste into a
field that renders as plaintext (page text comes back to it) — masked inputs only.

## Secret flows: putting values in without anyone seeing them

- **Generate:** `vault_generate` / `keepassxc-mcp generate --label Services/x` — the
  value is created by keepassxc-cli's own generator and staged; nobody prints it.
- **Pipe a value in:** `gh api … | keepassxc-mcp stage --label Services/x` — a
  service-minted key goes straight into the sandbox; it appears nowhere in the output.
- **Stage from a file:** the secret already exists as a one-line file on disk (e.g. a
  generated WireGuard key): `vault_stage_value` with `valueFile`, or `keepassxc-mcp
  stage --label Services/x --file <path>` — the server reads the file, the value appears
  nowhere in any conversation, and it is tagged `imported-from-file` (not on the
  rotation list). The file itself is left untouched.
- **A value already in the chat:** `vault_stage_value value:` stages it and honestly tags it
  `seen-by-model` — it goes on the rotation list.
- **Rotate a staged secret:** `vault_rotate` regenerates it inside keepassxc-cli and
  clears the exposure tag.

Every value written through these flows is tracked locally in `provenance.json`
(paths, origin tags, sha256 fingerprints — never values). `vault_audit` /
`keepassxc-mcp audit` lists which of your vault secrets were ever visible to a model;
agents are expected to run it at the end of a task and surface anything flagged. The
file holds no secrets and can be discarded whenever — worst case is an empty list and
rotating by hand.
