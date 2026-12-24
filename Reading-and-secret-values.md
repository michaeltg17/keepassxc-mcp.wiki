The write path ([promoting](Promoting-staged-changes)) keeps the master password away
from the agent by making a human type it. The read path follows the same rule, plus one
field convention that decides what "a secret" means.

## Where secrets live: the password field

The whole kdbx file is encrypted at rest — but once *anything* can read the entry, the
question is what reaches the agent. This tool's contract is deliberate:

> **The entry's password field is the secret.** Everything else — paths, titles,
> usernames, URLs, notes — is a label, visible to the agent by design. Attachment
> contents are never fetched by any tool (only name/size/sha256 for integrity
> receipts). So: **a value you want kept from the agent belongs in the password
> field; anything you write into notes the agent can read.**

`vault_get` shows the password line as `PROTECTED` and never includes the value;
generation and ingest receipts name the entry, its UUID and where the value came from —
never the value, never its length or a hash of it. The
full table with the honest caveats is in
[SECURITY.md](https://github.com/michaeltg17/keepassxc-mcp/blob/main/SECURITY.md)
("Field visibility").

## Reading the main vault: the reader session

By default the agent cannot read the main vault at all — not even names. A **reader
session** is what a human opens to allow metadata-only reads:

```sh
keepassxc-mcp reader     # in a real terminal; or ask the agent to call vault_reader_open
```

It prints an identity banner (its own path + sha256 — verify before typing), waits for
your Enter, then asks for the master password (hidden), and asks again after every answer that does
not unlock the vault: nothing counts the tries, and the window never gives up on its own — Ctrl+C in
that window is the give-up. The password lives only in that separate process; commands and results
travel as files, never through the agent's server. While it is open the agent may use:

- `vault_search <term>` → matching entry **paths only**
- `vault_get <path>` → title/username/URL/UUID/notes/attachment names — no password
- `vault_copy_allow <path>` → asks you, in that window, to allow that entry's password onto your
  clipboard (see the next section)
- `vault_copy <path>` → puts that entry's **password on your clipboard** for ~10 s so it can be
  pasted — only if you allowed it
- `vault_pipe_allow <path> <command> <args>` → asks you, in that window, to allow that entry's password
  going to that **exact command's standard input** (see the section after that)
- `vault_pipe <path> <command> <args>` → runs it, value on stdin, output masked — only if you allowed it

Everything in that window is answered by a keystroke — the Enter gate, the master password, the copy
question, the command question. There is deliberately no second, scripted way to answer it: `reader`
(like `promote`) refuses
a piped stdin, says why, and exits 2, so a script can never type your master password or grant a copy
on your behalf. If you are working through an agent, `keepassxc-mcp reader-window` — or asking it for
`vault_reader_open` — is how a real window appears.

The same reasoning covers the other way a script can take the window away: if the window's **output** is
redirected (`keepassxc-mcp reader 2>log.txt`), there is nothing on your screen to answer, so it says so
and exits 2 rather than waiting at a question you cannot see. The reason goes in the file you redirected —
that is where you sent the window's words, and the exit code is what your terminal shows. Redirecting the
*other* stream (`keepassxc-mcp reader 1>diff.txt`) leaves the questions on your screen, and the flow runs
as usual — but that is not a supported way to keep a copy of anything: a saved diff would be a file holding
part of your vault's shape (paths, groups, entry UUIDs) with no provenance record and no rotation prompt,
which is the same reason values stay out of files here.

The session closes with Ctrl+C in its window (in a *real* terminal - embedded terminal
panes in agent apps may not deliver the interrupt), when the agent calls
`vault_reader_close`, after its idle timeout (default 10 idle minutes; set your own with
`readerIdleMinutes` - the number in the window's banner is the number it will use), or when the last agent
session that was asking it things exits. That last ending follows **every** agent session using the window,
not just the one that opened it: one reader serves all of them, so closing one chat or editor does not make
you press Enter and type your master password again for another one. A window you started yourself
(`keepassxc-mcp reader`) is not under that watch at all - no agent's requests can put it there; it ends when
you close it, or when it idles out. Every one of those endings finishes what the session started before it goes:
a copy that is still counting down is cleared as the window closes, instead of left to change your
clipboard after nobody was there to say so, and no session record of that window's survives it - only
a window killed by the OS itself leaves a stale record behind, and that one never looks live because
the process in it is gone. It can
never write anything to the vault: reads never bypass the approval gate. Only one read session can
be open at a time — a second `reader` refuses to start while one is live, because each window holds
its own copy and command permissions and they would answer the same queue. The close summary counts what
the session did: `vault writes : 0`, `copy asks : N`, `clipboard copies : N` with one line per
entry saying how many copies you had allowed, and `pipe asks : N`, `commands run : N` with one line per
entry-and-command pair. It also lists what the session looked **at**: every search term and entry path it
was asked for, how often, and which of those answers came back an error. That list is terms and paths, never
a value — `search` answers with paths and `get` answers with the password masked, so this window never holds
a value it could name. Repeats of the same lookup appear once, counted; the protocol files are the complete
record.

**Several agent sessions can share that one window, and none of them can lose a request.** Every request and
every answer is its own file, named by the request's own id: two agents asking at the same time are two
requests in a queue, not one overwriting the other, and no agent can read or delete an answer written for
someone else. The window still serves them one at a time, oldest first - it is one human at one keyboard, and
while it is waiting for you to answer a question, the requests wait too. An agent that gives up waiting takes
back its own request and leaves everybody else's. When a window opens it clears the answers nobody is waiting
for any more, and it **answers the requests it finds** rather than discarding work that happened to be asked
for in the gap between two windows.

Sharing it also means the window does not belong to whichever agent opened it. It stays open while any of
those sessions is alive and asking, and it closes when the last one stops talking to it - quitting one chat
never costs another one a password prompt. A window **you** started with `keepassxc-mcp reader` is a
different case on purpose: no agent's requests can put it under that watch, only you or its idle timeout ends
it.

## Getting a value out for a paste: `vault_copy_allow` + `vault_copy`

Sometimes the task is not "tell me the secret" but "log in". That is what this pair is for: the
reader asks keepassxc-cli to put one entry's password on **your desktop clipboard**, and
keepassxc-cli clears it again ~10 seconds later. The value is written inside keepassxc-cli's own
process — it never enters the agent's server, the reader's protocol files, or the tool result.

**A copy never outlives its session.** Close the reader while a copy is still counting down and the
window says so (`this session is ending — clearing that copy now`), the clipboard is cleared, and the
reader exits. Nothing is left holding your password after the window is gone, and nothing clears your
clipboard a few seconds later behind a process you cannot see.

**You allow it one entry at a time.** Before any copy, the agent must ask, and the question appears
in the reader window, naming the entry:

```
Copy the password for 'Network/router-admin'?
   agent says : the router's admin login page, to sign in
   this replaces what is on your clipboard now, and it clears itself in 10 s
   [y = just this one copy · a = this entry, whole session · n = no · any other key changes nothing]
```

The `agent says :` line is the agent's own reason, and the tool will not ask without one: it has to say in
one line what the copy is for and where the value is going. It is labelled as the agent's statement because
that is all it is — this program checked nothing about it. An entry path tells you *which* password; it does
not tell you what is about to happen to it on your desktop, and that is the thing you are being asked to
allow.

- **y** — that entry, exactly one copy. The next copy of it is refused.
- **a** — that entry, as often as the agent needs it, until the session ends.
- **n** — no. The refusal stands for the session; asking again does not interrupt you,
  and only a deliberate re-ask (`again:true`) reopens the question.
- **every other key** — nothing at all. Not an answer, not a refusal: the window says so
  (`'<key>' is not an answer — nothing was recorded`), repeats the key line, and keeps the question
  open. A stray Enter or Esc can never decide an entry by accident, which matters because a refusal
  is sticky.
- **a yes that still stands is never asked about again.** Not by the agent, not with `again:true`:
  an entry you allowed (one copy pending, or the whole session) is answered from the earlier
  decision and only logged in the window. A session permission therefore ends when the window ends,
  never by re-asking.
- **saying nothing is not an answer either.** After 2 minutes the question is dropped, nothing is
  granted, and the agent is told to ask you in chat instead. And it undoes nothing: when the question
  was a re-ask, whatever you decided earlier keeps standing, exactly as sticky, and the window records
  an unanswered question instead of a decision you never made
  (`clipboard none : … — nobody answered: your earlier answer still stands …`). Stepping away from the
  window has never changed your mind here.

The only two questions that can come back to you are a no you are reconsidering, and a fresh copy
after a one-time permission was used up. Either one opens by naming the answer it replaces —
`you said no to this entry earlier in this session — this answer replaces it` — so a second prompt
never looks like a first one.

What the agent is told is which of three things happened: the question reached you and you answered
it, it reached you and you were not there, or it was answered from your earlier decision without
interrupting you at all. That distinction is not decoration: the answer on its own cannot carry it —
a no you have just reversed and a yes that had been standing are both "allowed for this session" —
and an agent that cannot tell them apart starts reporting decisions you never made.

There is no "any entry" permission, and there never will be: one entry, one decision. Permissions
live in the reader window's process only — never on disk — so they cannot outlive the session. The
agent is told at the start of a task to ask once per entry it plans to use, so you get one
interruption up front rather than one per paste.

Why the gate exists: a copy **replaces whatever you had on your clipboard**, and nothing in this
program can put that back (reading the clipboard is forbidden — see below). The log tells you
afterwards; this asks you first.

What you will see:

- the tool answers with the path and the deadline, never the value;
- the **reader window** logs the ask, the answer, each copy and each expiry with timestamps
  (`clipboard allow: …`, `clipboard copy : Network/router-admin → your clipboard (clears in 10 s)` …
  `clipboard clear: … — the 10 s timer ended`), so you can tell whether a paste landed in time, and the
   `· for:` part of each copy line is the reason the agent stated with its ask - the log says why a
   copy happened, not only that it did);
- a second copy right after the first takes over the timer — the newer value is the one that
  survives, then clears on its own;
- a request for an entry you never allowed is refused, in the tool result and in the window log, and
  the agent is told what to do about it (ask you, or drop it).

**The clipboard is write-only.** The agent may use it to *paste* (a Ctrl+V keystroke into a masked
field), and must not read it back — not with a vault tool, not with a shell command, not even if
you ask. There is deliberately no tool that reads the clipboard, and that is not shyness: a
clipboard read would put a password in the model's context with no provenance record and no
rotation prompt, which is the one guarantee this tool exists to keep. There is no other route
either: no tool in this server hands a vault password to the model, and none is planned. If a task
genuinely needs the value itself rather than a paste, the agent says so and asks you — opening the
entry in the KeePassXC desktop app is your action, not the agent's.

This opens no new trust boundary: you typed the master key into a window the agent cannot read, you
allowed this exact entry, and the value lands on the same clipboard a manual Ctrl+C in the
KeePassXC desktop app would use. What differs is that it clears itself, every step is logged, and
nothing you did not allow can be copied at all. The agent also will not paste into a
field that renders as plaintext (page text comes back to it) — masked inputs only.

## Running a command with a password: `vault_pipe_allow` + `vault_pipe`

A clipboard is useless when there is nothing to paste into. The other half of "log in for me" is: a
program has to *receive* the secret — `docker run -i <image> --hash-password` writing a verifier into a
file, a CLI that reads a token from stdin, a script that posts it somewhere. That is what this pair
does: the reader reads one entry's password and runs **one command you approved** with that value on
its **standard input**, then answers with the command's exit code and its output with the value masked.

The value goes on stdin, and that choice is the design:

- **not an argument** — an argument is visible in the process list, in shell history, in a crash dump,
  and in any error message that echoes the command line;
- **not the environment** — a child's environment block stays readable for its whole lifetime
  (`/proc/<pid>/environ`, and `ps e`), long after the one place it was needed;
- **stdin** — written once, read once, and when the pipe closes there is no addressable copy left.
  The bytes are exactly the value then one line feed — never a carriage return, so a program that reads
  a line receives the value and not a line ending of its own to strip.

**You allow the command, not just the entry.** The question appears in the reader window with the whole
command line, because a command can do more with a password than show it to you:

```
Run a command with the password for 'Services/docker-ui-admin' on its standard input?
   agent says : hash it inside the container, which reads the password from stdin
   command  : ssh -o BatchMode=yes unique@192.168.1.46 "docker run --rm -i myimage --hash-password"
   the password goes on that command's standard input only — never an argument,
   never its environment — and whatever it prints comes back to the agent masked
   [y = just this one run · a = this command, whole session · n = no · any other key changes nothing]
```

The keys mean the same as in the copy prompt, but the permission is narrower: **that entry with that
exact command**, name and every argument. `a` means "you may keep running *this* command with this
password" — which is what rotating a credential repeats — while a command that differs by one argument
is a new question. No shell is involved, so an argument you approved cannot quietly become a second
command.

The `agent says :` line matters more here than it does for a copy, because a command line cannot answer the
real question: `ssh host "bash /tmp/x.sh"` says which program starts, not which program reads the standard
input or what it does with your password. The agent has to say that part, in one line, and the window puts it
above the command. It is attributed as the agent's claim and never presented as a fact, and it changes nothing
about the permission - the decision is that entry with that exact command. So a re-worded reason never asks
you the same thing twice; what a re-check of a standing answer shows instead is the drift, in parentheses
(`(the reason it says now: ...)`) - because otherwise you have no way to notice that the reason moved
underneath a yes you already gave.

What you will see:

- the tool answers with the exit code and the command's stdout/stderr **with the value replaced**
  (`[REDACTED]`), never the value itself. A command that transforms it — hashes it, encodes it — may
  return that transformed form, and that is the point of such a command; it is also why you read the
  command line before it runs;
- the **reader window** logs every ask, grant, refusal and run with the exact command line
  (`pipe ask : …`, `pipe allow : … — allowed: this command, for the whole session`,
  `pipe run : … (up to 30 s · stdin only · output masked) · for: why the agent asked`,
   `exit 0`), and the close summary counts
  `pipe asks` and `commands run` separately from clipboard copies — handing a password to a program is
  a different event from pasting one;
- the value exists in the reader's memory only for the length of that one call; nothing here writes it
  to a file, and no copy is kept after the run;
- each run is time-bounded (30 s by default, up to 300 s if the agent says it needs longer) and on a
  timeout the command's whole process tree is stopped, so nothing you allowed keeps running out of
  sight;
- a run for a command you never allowed is refused — with a note when you *did* allow a similar one,
  since that is the common case.

**What you are granting, plainly:** that command runs as you, on this machine, with your normal
permissions. It may write a file or open a network connection. The review is reading the command line
and pressing `a`; there is deliberately no allow-list in a config file you would be asked to trust
instead.

## Secret flows: putting values in without anyone seeing them

- **Generate:** `vault_generate` / `keepassxc-mcp generate --label Services/x` — the
  value is created by keepassxc-cli's own generator and staged; nobody prints it.
- **Pipe a value in:** `gh api … | keepassxc-mcp stage --label Services/x` — a
  service-minted key goes straight into the sandbox; it appears nowhere in the output.
- **Stage from a file:** the secret already exists as a one-line file on disk (e.g. a
  generated WireGuard key): `vault_stage_value` with `valueFile`, or `keepassxc-mcp
  stage --label Services/x --file <path>` — the server reads the file, the value appears
  nowhere in any conversation, and it is tagged `imported-from-file` (not on the
  rotation list). The file itself is left untouched.
- **A value already in the chat:** `vault_stage_value value:` stages it and honestly tags it
  `seen-by-model` — it goes on the rotation list.
- **Rotate a staged secret:** `vault_rotate` regenerates it inside keepassxc-cli and
  clears the exposure tag.

Every value written through these flows is tracked locally in `provenance.json`
(paths, UUIDs, origin tags, timestamps — never the value and nothing derived from it).
`vault_audit` /
`keepassxc-mcp audit` lists which of your vault secrets were ever visible to a model;
agents are expected to run it at the end of a task and surface anything flagged. The
file holds no secrets and can be discarded whenever — worst case is an empty list and
rotating by hand.
