Behaviors verified against KeePassXC 2.7.x–2.8.x (`keepassxc-cli`) while building this tool:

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
- `rm` takes **one entry per invocation** (batching several paths exits 1 with
  "Too many arguments") and **moves entries to the vault's Recycle Bin** — it does not
  purge (there is no purge flag). Recycled entries disappear from `ls` **at their
  original path** and are restorable in the GUI; with `-R` the bin itself shows as a
  `Recycle Bin/…` group holding **titles only** — the group path is lost, and `show`
  does not resolve the original path. `rm` on a bin path deletes **for good**, which
  frees the original path for a fresh `add` — this is the re-stage recovery: any
  staging write that finds a parked same-title copy purges it and creates live.
  `rm -q` still reads the db password from piped stdin (no `--stdinpass` option).
  Listing/manifest code must therefore ignore the Recycle Bin rather than assume
  removal = deletion — and write success must be verified against the live listing,
  because `show`-based checks alone can silently confirm a parked copy (0.4.0 anomaly).
- `rmdir -q <db> <group>` removes a group **with its entries** (recursive — verified: the
  parked copies went with the bin group), and exits 1 "Group … not found" when the group
  does not exist. That error is the natural no-op for "clear the bin if present".
  **It does not delete**: verified on 2.8.0 (2026-12-23, #90), it parks the group in *that
  database's own* Recycle Bin — after `rmdir Services` the tree reads
  `Recycle Bin/ Gone Services/ infra/ [empty]`. Anything that prunes groups out of a
  database must therefore prune **before** clearing that database's bin: clearing the bin
  first leaves the pruned groups alive in it, one merge away that becomes the target's
  problem (see the `merge` bullet).
- `merge` copies the source database's structure **wholesale**: every group (empty groups
  appear in the dry-run as `Added: … (Number of entries in group: 0)`) and, if the
  source's Recycle Bin is non-empty, the bin group and its parked copies are carried into
  the target (0.4.0 field: the staging bin appeared in the main vault as
  `/Passwords/Recycle Bin` with six old test entries). Merge takes no hint from "deleted"
  — sanitize the source file first (promote merges a throwaway copy of staging with its
  entry-less groups pruned *and* its bin cleared, in that order; the real staging file is
  never touched until the success flush). The order is not cosmetic, it is the difference
  between a clean diff and a wrong one: a source group parked in the source's own bin, with
  the same group UUID already in the target, makes merge move the **target's** group into
  the target's bin — `Moved: '/Passwords/Recycle Bin/Services' · Previous location: Services`
  (measured, #90). Where the pruned group is already identical in the target, merge is a
  no-op: `Database was not modified by merge operation.`
  Path space: the merge diff prints **absolute** paths including the root group's name
  (`db create` names it `Passwords`), while `ls -q -R -f` prints root-relative paths and
  never prints the root group itself. Do not feed a diff path to `rmdir`.
- `clip -q <db> <entry> <ttl>` copies the entry's password to the OS clipboard and clears it after
  the TTL (verified on 2.8.0 Windows and 2.7.6 Ubuntu, 2026-12-14). Behaviours that shape the F6
  implementation: a non-zero TTL makes the process **block for the whole TTL**, and the clipboard is
  already cleared by the time it exits (measured 5.2 s for a 5 s TTL) — so the reader starts it
  detached and confirms the write by the child still being alive. `ttl 0` returns at once (~55 ms)
  and **leaves** the value. A **display is not required, a clipboard provider is**: headless Linux
  with no provider exits 1 immediately with `All clipping programs failed`, while the same CLI under
  `xvfb-run` with `xclip` installed writes the value and `xclip -selection clipboard -o` reads it
  back — which is why the test capability is probed at runtime instead of branched on OS.
  `-a <attribute>` (default `password`) and `-t` (TOTP) exist; the tool exposes neither yet.
- `show -s` / `--show-protected` prints the **password in clear text** (verified 2.8.0 Windows,
  2026-12-16: plain `show` and `--all` print `Password: PROTECTED`, `-a Password` alone prints an
  empty value, `-s -a Password` prints the value). So a reveal flow is technically available —
  and is deliberately not used for anything the model sees: no flow of this program puts a vault
  value in model context (SECURITY.md inv. 12, SPEC.md section C). What it is used for is narrow
  and fixed: handing one approved command its standard input (`vault_pipe`, F13), a human checking
  a value by hand in a terminal, and the test suite reading a vault with its own CLI child to
  confirm a value arrived intact. Nothing else asks for it - the second clear-text read the product
  used to have, which hashed a value for the provenance sidecar, is gone.
- `export` supports only `xml|csv|html` (no json) — structured reads come from parsing
  `ls`/`show` output.
- A fresh `db-create` database has a single root group; entry/group paths given to
  `add`/`mkdir`/`show` resolve relative to it, and the same relative paths work after a
  merge into another database.
