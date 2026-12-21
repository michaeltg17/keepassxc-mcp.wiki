Deliberately out of scope for v1:

- Secret backup/rotation tooling (general hygiene, not this tool's purpose)
- Remote/TCP or multi-machine deployment
- KeePassXC's browser-integration protocol
- Reading main-vault secrets into the conversation. No reveal verb, no clipboard read: a password may be
  given to **you** (the clipboard) or to **one command you approved** (its standard input), and the agent
  may not read either back. If a task needs the value itself, the agent asks you and you open the entry
  in the desktop app.
- Writing vault values into files (an `.env`/Environments-style substitution) or putting them in a child
  process's **environment**. Both leave a copy of the value sitting where nobody reviewed it. Running a
  command with a value *is* in scope now (`vault_pipe_allow` + `vault_pipe`, SPEC.md F13) — over
  standard input, one command at a time, with your permission for that exact command line — which is the
  case that turned out to be real: hashing a password into a service's secrets file, where there is no
  field to paste into.
- Deleting a main-vault entry from the agent — delete it in the KeePassXC GUI, where it goes to the
  vault's Recycle Bin and stays restorable. Discarding a **staged** entry before promote is
  `vault_staged_remove`, and that is the case that actually comes up.
- Selective per-entry promotion (promotion unit = the whole staging database)
- Keyfile-based auth for the staging database

Some of these once had flow numbers in SPEC.md (F5 reveal, F7 inject-exec, F8 file substitution,
F9 verify, F11 main-vault delete). They were considered and closed; the reasoning is in SPEC.md
section C, and those numbers are not reused. One of those needs turned out to be real and is built —
as **F13**, narrower than F7 was: standard input rather than the environment, one command at a time,
permission per exact command.
