Several agent chats are several `keepassxc-mcp` processes. Every OpenCode (or Claude, or Cursor…) session that
has this server registered starts **its own** `keepassxc-mcp` process, and they all read the same
`config.json`, write to the same staging database and keep the same audit list. That is the normal state of a
machine with more than one project open, and nothing here asks those sessions to take turns - so the question is
what happens when two of them change the same thing at the same moment.

The rule they follow: **an operation that cannot be applied safely is refused and explained, never applied to
information nobody saw.** Silent loss is the failure this page is about, because it is the one neither the
receipts nor the windows used to mention.

## Staging: one writer at a time

`keepassxc-cli` takes no lock on the database file, and this program never re-implements kdbx file handling, so
there is nothing inside the write to coordinate it. Instead, every operation that would change staging -
`vault_stage_entry`, `vault_stage_value`, `vault_generate`, `vault_rotate`, `vault_staged_remove`,
`vault_promote`, and a `promote` run - first **claims** staging and holds that claim for as long as it works:

```
Staging is in use by another session (pid 41812, running promote, since 2026-12-24T16:02:11Z) — nothing
was changed here. Try again once it is done; a session that crashed leaves its claim behind and the next
caller drops it.
```

What that sentence is promising is the part worth checking: **nothing was changed here**. The second session did
not half-stage an entry, and it did not lose one while both writers exited cleanly - which is exactly what
happened before, with a clean exit code on both sides and one entry simply not in the file afterwards.

The claim is a file next to your staging database (`staging.kdbx.claim`) holding three things: the pid of the
process that holds it, the operation it is running, and when it started. It never holds an entry value.

- **A claim is about a process, not a clock.** A session that crashed leaves its claim behind, and the next
  caller notices the pid is gone and takes staging anyway. There is deliberately no timeout: a timeout cannot
  tell a crashed session from one that is thinking, or a machine that was asleep.
- **Reads are never blocked.** `vault_search`, `vault_get`, `vault_list_staged`, `vault_audit` and `status`
  never take the claim and never wait for one. A question can always be answered.
- **Who holds it is visible:** `keepassxc-mcp status` has a `staging in use` row naming the pid, the operation
  and since when. That is the row to read when a chat tells you it was blocked.

## A review holds staging, on purpose

Pressing Enter at the promote prompt starts the review, and the review keeps the claim until that window ends.
So while a human is reading a diff, an agent cannot stage - it is told to wait, and `status` says who is being
read.

That is the one real cost of this design, and it is deliberate: the review is produced from a *copy* of the
staging file, and the commit at the end replaces that file wholesale. An entry staged during someone's review
would be missing from the promotion they just approved, with no warning at all. Two promote windows at once are
refused the same way. A window you opened and walked away from is the situation to notice - the refusal names
the pid and how long it has been held, so the reason is never a mystery.

## The audit list, the promotion request, the promote bookkeeping

Three small JSON files beside your config (`provenance.json`, `pending-request.json`, `state.json`) are
read-modify-written by every session, and two sessions writing one of them used to overwrite each other: the
merge logic in this program is correct, and the *base* it was applied to was stale, which is why nothing was
thrown. They are now written as a change re-applied to the file as it is on disk, and if the file moved while
the change was being composed, the change is applied to that newer file instead.

If it collides three times in a row, the write is refused and said, with the remedy:

- a provenance record that could not be recorded: the entry **is** staged; the audit list is what is missing it,
  and `vault_audit_dismiss` clears a leftover record,
- a promotion request that could not be updated: `vault_promote` re-snapshots it from what staging really holds.

Losing a provenance record is not a bookkeeping detail: a value a model has seen is only ever brought back for
rotation because that record exists.
