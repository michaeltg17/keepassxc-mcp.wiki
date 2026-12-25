## Strategy

Integration only — no mocks of the thing that matters. The suite drives the real
`keepassxc-cli` against throwaway `db-create`d databases in a temp dir (fake config
pointing at them, both main variants: password-only and password+keyfile).

- **CLI wrapper tests** — stdin passwords, keyfile combo, attachment round-trip with
  sha256 comparison against the bytes actually stored in the kdbx, dry-run-vs-merge.
- **CLI approver e2e** — `keepassxc-mcp promote` in a real terminal window (a pty), answered with
  keystrokes: Enter at the review gate, the master password typed one key at a time, then `y` at the
  one question, which stands below the live diff. Asserts the
  dry-run diff, the merge, attachment hashes, staging flush, request cleared, state recorded. Deny
  path (`n` after reading the diff, and that the question is asked exactly once and never before the
  password), a password typed wrong as often as the human likes (the prompt re-asks, and nothing
  numbers the tries), giving up with Ctrl+C at either prompt, and "no pending request" are covered too.
- **MCP e2e** — launches the built exe in mcp mode and speaks stdio JSON-RPC through the
  official SDK client: initialize → tools/list → `vault_stage_entry` → `vault_list_staged`
  → `vault_promote`, asserting recorded sha256/size and that the main vault stays
  untouched.
- **Reader + clipboard e2e** — a real `reader` window, its master password typed key by key, driven
  over the exact file protocol; `vault_copy_allow`/`vault_copy` through MCP with the real OS clipboard
  read back by the test. The two claims asserted together: the value **does** reach the desktop, and
  it appears in **nothing** the agent can read (tool receipt, protocol-file bytes on disk, window
  log). Timer behaviour is asserted too — the clipboard really does go empty, and a newer copy keeps
  its value past the older copy's timeout. Permission rules (INV-G) get their own file: `y` allows
  exactly one copy, `a` allows that entry for the session with no second prompt, `n` sticks and is
  only reopened by a deliberate re-ask, **any other key decides nothing** (the question stays open),
  **a yes that still stands is never asked about again** (with or without `again:true`, and the
  window records the attempt), a spent one-time permission can be re-asked and that prompt names the
  answer it replaces, no answer grants nothing (and leaves the session usable), **an unanswered re-ask
  leaves the earlier decision standing** rather than cancelling it — and the agent's receipt says
  whether the human was asked at all, which the grant name alone cannot say, and a wrong path
  produces no prompt at all — the human's keystrokes are typed at each prompt as it appears, through
  a real pseudo-terminal (ConPTY on Windows, a POSIX pty on Linux), never pre-fed into a pipe. The
  tool-list test is set-equality, which is also the guard that no clipboard-*read* tool ever sneaks
  in.
- **Shared reader queue e2e** — one real reader window and TWO real MCP servers over one config (#87). The
  window is parked at a copy question the human has not answered, because that is the only moment two
  requests are genuinely in the queue at once — and it is the state a person is really in when they are
  asked something while a second agent keeps working. Asserts the queue holds both requests, each server
  gets **its own** answer with neither timing out, and nothing is left on disk afterwards; that a client
  which gives up takes back only its own request and does not wedge the queue for the others; and that a
  new window clears the answers nobody collected while still answering the requests it finds.
- **Orphan guard across two agent sessions** — the same shape, for #88: a real reader window launched with
  `--server <pid>` naming a real process the test starts and can kill, plus a second real MCP server over the
  stdio transport. Asserts a window is not closed by its launch argument while an agent that is alive is asking
  it things, that the pid in `reader-session.json` moves to the live one (a stale pid there is what everything
  reading that file next would repeat), that the session which **opened** the window dying leaves the window
  open and still answering, and that the window does end — with the reason in its own transcript and no session
  record left — when the last live session goes. A third case is the other direction: a window started with no
  `--server` (what `keepassxc-mcp reader` does) never takes that watch, so no agent's request can close a
  human's window. The pids are real processes, not made-up numbers, because the guard asks the operating system
  whether a process lives; `ProtocolProbe.AskRaw` writes a request carrying a chosen pid when the claim is about
  what a window does, not about what a client chooses to send.
- **Two sessions, one staging file** (`ConcurrencyTests`, #89). The claim cases are ordinary e2e and they are
  deterministic, because a claim is a fact on disk a second caller reads before it touches anything: a real MCP
  server refused by a claim naming a live pid (nothing staged, the holder's claim untouched, no leftover `.tmp`);
  the same server served when that pid has really exited (a real child the test started and waited for, because
  the guard asks the operating system, not a number); `status` naming who holds staging; and the sharpest one —
  a real `promote` window in a pty, left at its merge question, while a second server is told staging is in use,
  then answered `n`, after which the next stage really works.
  The sidecar guard is the one case asserted at the file rather than through a tool, and the reason is a fact
  about races: no tool surface can force two processes to interleave their writes, while the guard is defined
  against exactly one interleaving — the file changing after a change was composed but before it was written. So
  the test applies a change through the real `ProvenanceStore.TryApply` and lets another write land mid-change,
  then asserts both records survive, and (with the file changing on every attempt) that the write is **refused**
  after `SidecarFiles.MergeAttempts` and leaves the change out of the file rather than half-applying it. Nothing
  is stubbed: real files, the real loop.
- **status mode** — config shown, `stagingPassword` never present in output.

The suite **skips itself** when keepassxc-cli is unavailable (the plan's prereq gate);
set `KEEPASSXC_CLI=/path/to/keepassxc-cli` to point it explicitly. The window tests skip on their
own gate (`RequiresPtyFact`) — a host that cannot create a pty says so in the skip reason rather
than reporting a green run that never exercised a terminal. One gesture is terminal-bound and the
suite says which host, never which OS: writing 0x03 into the ConPTY of a Windows **desktop** host
reaches the child as neither a key nor a console signal, so on that machine the Ctrl+C test reports
that and skips — while the GitHub `windows-latest` runner's ConPTY does deliver the interrupt and its
leg runs the test and passes it (0 skipped there, at 77/77 as far back as Dec 17), and a POSIX pty
delivers it as SIGINT. What an actual terminal emulator sends stays the manual check in
`MANUAL_TEST.md`.
The clipboard tests skip on
their own gate (`RequiresClipboardFact`), which **probes** rather than guesses: it runs a real
`clip` round-trip on a throwaway database and skips with the CLI's own error if the environment has
no clipboard provider. Same for the OS: Linux under Xvfb with `xclip` passes, headless Linux
without one skips — nobody has to remember which platforms "should" work.

### How a test body is written

Every test body is narrated in one dialect: `//Given` sets up the state, `//When` performs the one
action, and every independently checked claim starts its own `//Then: <short label>` group. A test
that checks three things carries three `//Then:` groups, each sitting above the assertions it names:

```csharp
//Given a main vault entry and a reader window whose prompt will be answered with one keystroke.
…
//When the agent copies the entry once
var first = await ClipboardHarness.CopyAsync(h, "Inbox/OneEntry");

//Then: the grant is real — the value reaches the desktop
Assert.True(first.Ok, first.Error);
await ClipboardHarness.AssertClipboardShowsAsync(reader, t => t == secret, "the one allowed copy", 5);

//When it copies the same entry a second time
var second = await ClipboardHarness.CopyAsync(h, "Inbox/OneEntry");

//Then: it is refused, with the reason the agent can act on — `y` spent itself
second.Ok.Should().BeFalse("a one-time permission must not cover a second copy");
```

The label is the point: it is what a reader scanning a red run is looking for, and it is what makes a
20-assertion test reviewable at all. One blank line separates a group from what comes before it, and the
marker sits directly on the code it describes — that spacing is part of the shape, not decoration. Text may
follow a marker on the same line — these comments say
*why* a fact is worth holding, not only what it checks — but one line never carries two phases, and
`// and:` / `// but` are prose continuations inside a group, never phase markers. A probe or a guard
has no phase to name, so it gets no marker rather than a decorative one. (AGENTS.md pins the same
dialect for agents, with the reference example it was copied from.)

### What the manual drill is for

`MANUAL_TEST.md` is deliberately short. It contains only what no automated run can produce: the
**installed** binary rather than the build output, a real vault, a real desktop clipboard, a real
terminal you opened, and a human deciding whether the screen reads as intended. Everything else it used
to ask a person to walk is listed at the bottom of that file with the test class that proves it — the
point of that list is that a green suite is not a reason to re-do a step by hand, and a future release
does not quietly re-add one. If a manual step seems worth adding back, the honest question first is
which test cannot prove it.

```sh
dotnet test
```

Which SDK builds it is not a matter of taste: `global.json` pins an exact SDK version with
`rollForward: disable`. Every CI leg installs from that file, the Linux image tag is built from it, and the
container's entrypoint refuses to run if the image and the pin disagree — so the three legs and the shipped
binaries compile with one compiler. A dev machine with a different SDK gets a loud "A compatible .NET SDK
was not found" instead of a quiet difference; install the pinned SDK or bump the pin in one commit.

### The Linux half, locally (the part Windows cannot fake)

Some of the suite can only be proven on Linux, because it is a property of the OS's terminal driver and
not of this code: keepassxc-cli's clipboard under **Xvfb + xclip**, and the Ctrl+C gesture where the
terminal is the one that refuses to pass it on — a POSIX pty hands it over as `ISIG` → SIGINT → the
app's handler, and the CI Windows runner's ConPTY passes the byte through, so that leg runs the test and
passes it. It is a **Windows desktop console** host where the test pty delivers `0x03` as neither a key
nor a signal; there, that test says so and skips. Name the host, never the OS — a green Windows leg is
not evidence that this code was never asked about Ctrl+C.

So the Linux environment lives in `ci/Dockerfile.test`, and the same image is used twice — CI builds
it, and this wrapper builds it against your working tree:

```sh
./ci/test-linux-docker.ps1                              # the whole Linux leg
./ci/test-linux-docker.ps1 -Filter ConsentKeystroke     # one class: the inner loop
./ci/test-linux-docker.ps1 -Shell                       # inside the image, to debug the image
```

The entrypoint copies the tree to `/work` and drops `bin`/`obj` first, so a container run never writes
Linux binaries into the same build output your Windows leg uses (this repo has already been fooled once
by a silently stale binary). `/src` is mounted read-only, `--init` is passed because the reader's
child-process tests need a reaping PID 1, and `CACHE_BUST` (the ISO week) keys the apt layer **for local
runs**: fast within a week, fresh package versions the next week. In CI that layer is rebuilt every run
anyway — a runner's image cache starts empty — which is why the CI environment is fresh regardless.

This is **not** local CI and it changes no coverage: it is Linux only. The Windows leg stays on Windows
— its real desktop clipboard and its real console are the thing it tests — and macOS stays advisory.
The gate, the job matrix and the check names are exactly as before.

## CI

**The gate is two platforms: windows-latest + ubuntu-latest**
([`ci.yml`](https://github.com/michaeltg17/keepassxc-mcp/blob/main/.github/workflows/ci.yml)):
the Windows leg installs KeePassXC with `choco` and runs on the runner, with `KEEPASSXC_CLI` pointed at
the install path. The Linux leg builds `ci/Dockerfile.test` and runs the suite **inside that image**
— the SDK, `keepassxc xclip xvfb xauth` from the same Ubuntu archive the runner serves, and the test
command (`xvfb-run -a dotnet test -c Release`) in its entrypoint. `clip` needs a clipboard *provider*,
not a display, and Xvfb + `xclip` are the cheapest way to make those tests real there instead of
skipped. The entrypoint prints `dotnet --version` and `keepassxc-cli --version` first, so which
environment a run actually used is in its log rather than in this page, which would go stale.

**Both test legs stop on a clock rather than waiting forever.** Each leg's `dotnet test` carries
`--timeout 20m` — a .NET 11 testing-platform run policy that ends the run with exit code 3 when the
clock is reached. A wedged pseudo-terminal or a `clip` child that never returns then becomes a red leg
that says so, instead of sitting until the runner gives up on the whole job. The ceiling is about double
what this suite actually takes on a runner (~10 minutes a leg), so a slow machine is not a false defect.
The Windows leg sets it in `ci.yml`; the Linux leg sets it in `ci/test-in-container.sh`, because that is
where its `dotnet test` lives — one definition, so CI and `ci/test-linux-docker.ps1` stop at the same
instant.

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
that built them, and both carry the same string by construction — one step
(`.github/actions/read-version`) reads `<Version>` **once**, and its output feeds
the tag check, the asset filenames and the build's `-p:Version=`. The shared build
action takes that version as a required input and stops the run if it is empty
rather than quietly re-reading the csproj itself, so a broken grep fails loudly
instead of publishing `keepassxc-mcp--win-x64.zip` beside a release titled `v0.5.0`.

Recovery: a failed release job is re-run from the Actions UI (idempotent — it
skips if the release already exists). A release shipped with bad assets: delete
the Release (and tag) on the Releases page, then re-run that same main push run
to republish that commit — or bump the version and go through the normal
dev → PR → main flow, which is preferred for a security tool: every published
artifact traces to a reviewed diff.
