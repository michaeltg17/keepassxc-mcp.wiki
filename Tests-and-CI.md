## Strategy

Integration only — no mocks of the thing that matters. The suite drives the real
`keepassxc-cli` against throwaway `db-create`d databases in a temp dir (fake config
pointing at them, both main variants: password-only and password+keyfile).

- **CLI wrapper tests** — stdin passwords, keyfile combo, attachment round-trip with
  sha256 comparison against the bytes actually stored in the kdbx, dry-run-vs-merge.
- **CLI approver e2e** — `keepassxc-mcp promote` as a child process with fed stdin
  (`y\n<pw>\n`): asserts the dry-run diff, the merge, attachment hashes, staging flush,
  request cleared, state recorded. Deny path (`n`), wrong password, and "no pending
  request" are covered too.
- **MCP e2e** — launches the built exe in mcp mode and speaks stdio JSON-RPC through the
  official SDK client: initialize → tools/list → `vault_stage_entry` → `vault_list_staged`
  → `vault_promote`, asserting recorded sha256/size and that the main vault stays
  untouched.
- **status mode** — config shown, `stagingPassword` never present in output.

The suite **skips itself** when keepassxc-cli is unavailable (the plan's prereq gate);
set `KEEPASSXC_CLI=/path/to/keepassxc-cli` to point it explicitly.

```sh
dotnet test
```

## CI

GitHub Actions matrix on **windows-latest / ubuntu-latest / macos-latest**
([`ci.yml`](https://github.com/michaeltg17/keepassxc-mcp/blob/main/.github/workflows/ci.yml)):
`apt-get install keepassxc` / `brew install keepassxc` / `choco install keepassxc`, with
`KEEPASSXC_CLI` pointed at the Windows install path.

Triggers: pushes to `dev` and `main`, a **weekly scheduled run against `main`** —
the suite asserts on the runner's keepassxc-cli behavior and runners auto-update
KeePassXC, so a red scheduled run with zero commits means upstream CLI drift, not
your change — plus manual dispatch. There is **no `pull_request` trigger**: the
dev-push runs report against the PR head and satisfy the branch ruleset (PR
required, all three matrix jobs green, merge-commit only). That is only sound
because the ruleset's *branch must be up to date* policy is on — GitHub then
blocks the merge unless dev contains main's tip, which makes the merge commit's
tree identical to the tested dev tree. Keep that policy on, and open PRs only
from `dev` (a PR from another branch would have no checks and block safely).
Concurrency cancels stale in-flight runs when a ref gets a newer push.

## Releases

There is no separate release workflow: **the release rides CI on main.** The
release decision is the merged diff itself — the csproj `<Version>` is the single
source of truth, and merging a PR that bumps it to a version with no published
`v<Version>` GitHub Release makes the post-test `release-check` job build the six
single-file RID assets + `SHA256SUMS.txt` and create the release from the merged
PR's description. Merges that don't bump `<Version>` no-op. Tag and binaries can
never disagree: the `v<Version>` tag is created pointing at exactly the commit
that built them.

Recovery: a failed release job is re-run from the Actions UI (idempotent — it
skips if the release already exists). A release shipped with bad assets: delete
the Release (and tag) on the Releases page, then re-run that same main push run
to republish that commit — or bump the version and go through the normal
dev → PR → main flow, which is preferred for a security tool: every published
artifact traces to a reviewed diff.
