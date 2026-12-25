This is the only code path that ever touches the main vault password. Two ways to start
it — either way **the human types everything**:

- **Manual:** run `keepassxc-mcp promote` in a real terminal yourself.
- **Agent-opened window:** the agent calls the `vault_open_approver` tool — only after
  asking you in chat first — and a new terminal window pops up on your desktop running
  `promote` (or the agent runs `keepassxc-mcp promote-window`). The launcher pipes no
  data and gets no result back; the window waits for **your Enter** before showing or
  asking anything, and its banner shows the exe path + sha256 so you can verify what you
  are about to type into. Set `"allowAgentApproverWindow": false` in config to disable
  this mode entirely.

```
$ keepassxc-mcp promote
keepassxc-mcp promote — human approval for staged vault changes
this executable : /home/you/.local/bin/keepassxc-mcp (v0.2.1)
  its sha256    : 3f2b… (41,310,496 B) — verify before typing any password

Press Enter in this window to begin the review (nothing has been read or merged): _
main vault : /vaults/passwords.kdbx (password + keyfile)
staging    : /vaults/staging.kdbx
Requested 2026-11-16T03:00:00Z by vault_promote:
  entry      Inbox/Legal/Contract
  attachment Inbox/Legal/Contract :: contract.pdf (3072 B, sha256 9f2a…)

Master password for the main vault (input hidden): *****

merge --dry-run (computed now against the current main vault):
        Added: '/Passwords/Inbox' (…)
        Added: '/Passwords/Inbox'/'Contract' [{…}]

Merge these 1 entries into /vaults/passwords.kdbx? [y/N]y
Verifying promoted entries in the main vault...
OK: 1 entries promoted to the main vault; staging flushed; pending request cleared.
```

## Order of operations

1. Print the identity banner (own exe path + sha256) and wait for the human to press
   Enter in the window. `promote` (and `reader`) only run at a real terminal: with a piped
   stdin they explain that and exit 2, rather than letting a script answer for the human.
2. Load `pending-request.json`; refuse if none.
3. Warn if the main kdbx's mtime changed since the last promote (written by the GUI or a
   sync tool outside this flow).
4. Print the staged manifest: every entry path plus attachment name/size/sha256.
5. Ask for the master password with echo off (masked `ReadKey` loop), **and it asks until a password
   matches**: a wrong or empty answer is probed with a read-only dry-run, so a typo costs nothing, shows its (redacted) CLI error, and the
   same prompt comes back. Nothing numbers the tries and nothing stops at the third — an accidental
   Enter or Esc is just an empty answer, and it spends nothing. The prompt ends when a typed password
   passes that probe, when the human gives up with Ctrl+C, or when the input itself closes; the last
   two change nothing at all.
   `-k mainKeyfilePath` is applied automatically when configured.
   Nothing is asked of the human before this prompt. A merge confirmation used to stand here, and it was
   removed rather than left beside this one: it asked you to commit to a merge before anything that
   describes it had been shown, and this prompt is already a read-only probe of that same merge (#67).
6. Print the **live** diff — the output of the `keepassxc-cli merge --dry-run` that step 5's probe just
   computed against the current main vault. It is the same result, not a second run: what you read is
   exactly what the merge will do.
7. Confirm `y/N`, asked below that diff — ONE key, no Enter: only `y` says yes, and Enter, Esc or any
   other key means no, so nobody gets a merge they did not press. Only then does the real merge run.
   This is the flow's ONE question; `n` here, or Ctrl+C instead of answering it, changes nothing
   anywhere, because nothing until it has been read-only.
8. Verify every promoted entry and attachment in the main vault (re-export + sha256
   compare). Mismatch → staging kept, request kept, human warned.
9. Flush staging (delete + re-create), record last-seen mtime, clear the request.

## Refusals are no-ops

- Ctrl+C or `n` at any prompt → staging, vault and request all untouched.
- Staging claimed by another session (a `promote` review that is open, or another chat mid-write) → refused
  before anything is read or merged, and the message names who holds it. A review holds staging from your Enter
  until that window ends, so a review and a stage do not interleave — see
  [Several agent sessions at once](Several-agent-sessions).
- Exit codes: `0` merged, `1` error (no request, a failed merge, a verification problem), `2` denied —
  `n` at the confirm, or the input closing at the password prompt — and `130` on Ctrl+C. There is no
  exit code for "the password was wrong": the prompt asks again.
