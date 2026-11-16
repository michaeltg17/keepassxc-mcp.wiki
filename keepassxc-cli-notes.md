Behaviors verified against KeePassXC 2.7.x (`keepassxc-cli`) while building this tool:

- Unlock/creation passwords are fed via **piped stdin**, never argv. `db-create -p` and
  `merge` prompt twice (password, repeat / main, staging) — stdin lines match that order.
- A **keyfile+password** DB needs both in one invocation (`-k <path>` + stdin password);
  either alone fails. Keyfiles are config-supplied paths, never typed. XML v2 keyfiles
  avoid the "old key file format" warning that bare binary keyfiles produce.
- `merge --dry-run` prints the diff to stdout (`Added: …` on 2.7.10+; older builds say
  `Creating missing …` — the tests accept both); `-q` **silences the diff**, so merge is
  called without `-q` and the prompt echo is filtered out instead.
- `attachment-import -f` overwrites; `show --show-attachments` lists `name (size)`;
  `attachment-export` round-trips byte-identical (verified by sha256).
- `mkdir` walks one level at a time (no `-p`); creating an existing group exits 1 with
  "already exists". `add` on an existing entry fails, so re-staging uses
  `edit --notes` + `attachment-import -f`.
- A kdbx cannot have empty password **and** empty keyfile — hence `stagingPassword`.
- `ls -R -f` prints groups with a trailing `/`, entries without, and empty groups as the
  literal `[empty]`. The listing command is `ls`, not `list`.
- `export` supports only `xml|csv|html` (no json) — structured reads come from parsing
  `ls`/`show` output.
- A fresh `db-create` database has a single root group; entry/group paths given to
  `add`/`mkdir`/`show` resolve relative to it, and the same relative paths work after a
  merge into another database.
