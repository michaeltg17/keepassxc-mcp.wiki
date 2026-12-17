Deliberately out of scope for v1:

- Secret backup/rotation tooling (general hygiene, not this tool's purpose)
- Remote/TCP or multi-machine deployment
- KeePassXC's browser-integration protocol
- Reading main-vault secrets into the conversation. No reveal verb, no clipboard read: **the
  clipboard is the only output a password has**, and the agent may not read it back. If a task needs
  the value itself, the agent asks you and you open the entry in the desktop app.
- Writing vault values into files (an `.env`/Environments-style substitution) or injecting them into
  a child process's environment. Both would mean this program holds the value, and the clipboard has
  covered every case so far where a password had to reach an app.
- Deleting a main-vault entry from the agent — delete it in the KeePassXC GUI, where it goes to the
  vault's Recycle Bin and stays restorable. Discarding a **staged** entry before promote is
  `vault_staged_remove`, and that is the case that actually comes up.
- Selective per-entry promotion (promotion unit = the whole staging database)
- Keyfile-based auth for the staging database

Some of these once had flow numbers in SPEC.md (F5 reveal, F7 inject-exec, F8 file substitution,
F9 verify, F11 main-vault delete). They were considered and closed; the reasoning is in SPEC.md
section C, and those numbers are not reused.
