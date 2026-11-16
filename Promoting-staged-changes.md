Run this in a **real terminal** — never through the agent. It is the only code path that
ever touches the main vault password.

```
$ keepassxc-mcp promote
main vault : /vaults/passwords.kdbx (password + keyfile)
staging    : /vaults/staging.kdbx
Requested 2026-11-16T03:00:00Z by vault_promote:
  entry      Inbox/Legal/Contract
  attachment Inbox/Legal/Contract :: contract.pdf (3072 B, sha256 9f2a…)

Merge these 1 entries into /vaults/passwords.kdbx? [y/N] y
Master password for the main vault (input hidden): *****

merge --dry-run (computed now against the current main vault):
        Added: '/Passwords/Inbox' (…)
        Added: '/Passwords/Inbox'/'Contract' [{…}]
Verifying promoted entries in the main vault...
OK: 1 entries promoted to the main vault; staging flushed; pending request cleared.
```

## Order of operations

1. Load `pending-request.json`; refuse if none.
2. Warn if the main kdbx's mtime changed since the last promote (written by the GUI or a
   sync tool outside this flow).
3. Print the staged manifest: every entry path plus attachment name/size/sha256.
4. Confirm `y/N`, then read the master password with echo off (masked `ReadKey` loop).
   `-k mainKeyfilePath` is applied automatically when configured.
5. `keepassxc-cli merge --dry-run` → print the **live** diff → real merge.
6. Verify every promoted entry and attachment in the main vault (re-export + sha256
   compare). Mismatch → staging kept, request kept, human warned.
7. Flush staging (delete + re-create), record last-seen mtime, clear the request.

## Refusals are no-ops

- Ctrl+C or `n` at any prompt → staging, vault and request all untouched.
- Exit codes: `0` merged, `1` error/no request, `2` denied (`130` on Ctrl+C).
