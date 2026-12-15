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
- **Reader + clipboard e2e** — a real `reader` process with the password fed on stdin, driven
  over the exact file protocol; `vault_copy_allow`/`vault_copy` through MCP with the real OS clipboard
  read back by the test. The two claims asserted together: the value **does** reach the desktop, and
  it appears in **nothing** the agent can read (tool receipt, protocol-file bytes on disk, window
  log). Timer behaviour is asserted too — the clipboard really does go empty, and a newer copy keeps
  its value past the older copy's timeout. Permission rules (INV-G) get their own file: `y` allows
  exactly one copy, `a` allows that entry for the session with no second prompt, `n` sticks and is
  only reopened by a deliberate re-ask, **any other key decides nothing** (the question stays open),
  **a yes that still stands is never asked about again** (with or without `again:true`, and the
  window records the attempt), a spent one-time permission can be re-asked and that prompt names the
  answer it replaces, no answer grants nothing (and leaves the session usable), and a wrong path
  produces no prompt at all — the human's keystrokes are pre-fed on stdin, in prompt order. The
  tool-list test is set-equality, which is also the guard that no clipboard-*read* tool ever sneaks
  in.
- **status mode** — config shown, `stagingPassword` never present in output.

The suite **skips itself** when keepassxc-cli is unavailable (the plan's prereq gate);
set `KEEPASSXC_CLI=/path/to/keepassxc-cli` to point it explicitly. The clipboard tests skip on
their own gate (`RequiresClipboardFact`), which **probes** rather than guesses: it runs a real
`clip` round-trip on a throwaway database and skips with the CLI's own error if the environment has
no clipboard provider. Same for the OS: Linux under Xvfb with `xclip` passes, headless Linux
without one skips — nobody has to remember which platforms "should" work.

```sh
dotnet test
```

## CI

**The gate is two platforms: windows-latest + ubuntu-latest**
([`ci.yml`](https://github.com/michaeltg17/keepassxc-mcp/blob/main/.github/workflows/ci.yml)):
`apt-get install keepassxc xclip xvfb` / `choco install keepassxc`, with `KEEPASSXC_CLI` pointed at
the Windows install path. On Linux the test step runs under `xvfb-run -a` — a fake X server, no
desktop — because `clip` needs a clipboard *provider*, not a display, and that is the cheapest way to
make the clipboard tests real there instead of skipped.

**macOS is advisory and separate**
([`macos.yml`](https://github.com/michaeltg17/keepassxc-mcp/blob/main/.github/workflows/macos.yml)):
the same suite, `brew install keepassxc`, run **after** a merge to `main` and once a week — never for
pull requests, and nothing waits for it. That split is deliberate: hosted macOS runners have failed
by never being acquired by a runner at all, and while they did, the release sat blocked on a red
check that tested nothing. A red macOS run now means "a macOS-only bug exists, fix it forward", not
"this release may not happen". The job is deliberately not named `test*`, because both the branch
ruleset and the beta workflow select `test*` check-runs.

Advisory does not mean hidden: a red macOS run is seen from the **Actions notification e-mail**, and
nothing in CI files an issue or a board card for it. That is a deliberate choice, not an omission —
in practice most red macOS runs were the hosted runner itself being unavailable (a job no runner ever
picked up), so automatic reports were mostly noise about the runner rather than about the code, and a
human decides what to do about one when it arrives.

Triggers for the gating CI: pushes to `dev` and `main`, a **weekly scheduled run against `main`** —
the suite asserts on the runner's keepassxc-cli behavior and runners auto-update
KeePassXC, so a red scheduled run with zero commits means upstream CLI drift, not
your change — plus manual dispatch. There is **no `pull_request` trigger**: the
dev-push runs report against the PR head and satisfy the branch ruleset (PR
required, both `test (windows-latest)` and `test (ubuntu-latest)` green, merge-commit
only). That is only sound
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
