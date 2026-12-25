Every command that a human reads (`promote`, `reader`, `status`, `audit`, `generate`,
`stage`, `version` messages, usage) renders through one decision:

**Is this a real interactive terminal?** If yes → colored output with real structure. If
the stream is piped or redirected, `NO_COLOR` or `CI` is set, `FORCE_COLOR` is unset, or the
output goes anywhere a machine reads it → plain text, byte-identical to earlier releases. The
MCP stdio server never renders at all — its stdout is JSON-RPC.

When those signals disagree, the order is fixed: **`NO_COLOR` always wins**. Set it to any
value and you get plain bytes, whatever else is set — that is the
[no-color.org](https://no-color.org) contract, the one spelling other tools and shells
understand, and it beats the force flags below. `FORCE_COLOR=1` is the standard spelling of
"draw it anyway, I am piping": `keepassxc-mcp status | tee vault.txt` keeps the decoration you
see on your screen, the same way your other commands do. `KEEPASSXC_MCP_RICH=1` is this
program's own flag, and the test suite uses it to assert the *content* of a themed
screen per case. Both deliberately outrank `CI` (the suite runs on CI, and turning itself off
there would be a coverage hole that reports as green). Neither outranks you: if you asked for no
colour, you get no colour. A value that does not say yes — `FORCE_COLOR=0`, for instance —
forces nothing: asking for plain is what `NO_COLOR` is for, so that decision goes back to the
terminal itself. A suite that wants the themed path therefore has to say so in the child's own
environment rather than inherit one — which is also why this precedence is
asserted in both directions, with and without the flags.

This is not cosmetic policy: the whole test suite, shells and log files consume the plain
bytes, and nothing in the rendering can ever change what a tool output *says*.

## Two channels

Every word this program prints goes to one of two places, and the rule for choosing is *who reads it*:

- **the machine channel (standard output)** carries what a script may capture: the version line, `status`
  text, the receipt of `stage`/`generate`, the confirmation that `promote-window`/`reader-window` opened a
  window, and the `merge --dry-run` lines the approver shows you. In the MCP server this channel carries
  **only** JSON-RPC frames - that is why everything the server itself has to say about a failure goes to the
  other channel. Capturing a machine-channel file is possible, but only these receipts are a promise; the
  dry-run diff, for instance, is shown for the human in front of the window and is not a format to build on
  (see [Promoting staged changes](Promoting-staged-changes.md)).
- **the human channel (standard error)** is the window: the banner, the narration, the prompts and key hints,
  the `*` mask of a password, and the reason for every failure. This is the stream you read at a terminal, so
  if you redirect it there is nothing left to answer, and the modes that ask a question say so and stop
  instead of waiting invisibly (see [Reading and secret values](Reading-and-secret-values.md)).

An **entry value** belongs to neither: a value leaves this program through your clipboard or through the
stdin of one command you approved - never through a stream, never through a file. And a question never goes
to the machine channel, because a question nobody can see is a run that hangs.

In the code these are names, not file descriptors: `ConsoleUi.ForHuman()`, `ConsoleUi.ForScript()`, and the
prompt surface the keystroke prompts write to. Exactly one file in the program is allowed to touch the
streams themselves, and a test says so, which is why the rule cannot quietly break.

## One rendering

There is exactly one visual style and no setting for it: every section is drawn as a
titled square-cornered card, and every human decision step (confirming a merge,
unlocking a read session) sits in the same kind of box. There is no custom palette: the
documented screenshots always match what you see.

Color is semantic, never decorative: purple marks structure (card titles), grey is
border and secondary text, warm orange marks anything the human should act on, warnings
and safety notices like `[REDACTED` are orange-red, errors red, the diff of a pending
merge reads as green `+` / red `-` lines. Content never depends on color — the same
words arrive in the plain path.

## The human decision steps

The two moments where a human types something meaningful (confirming a merge, unlocking a
read session) are drawn as prompt boxes with the key hints next to them (`y` merge ·
`n` keep staging · Ctrl+C abort) and a standing reminder that the master password is only
ever typed there. This changes nothing about how input is read: the password prompt is
still masked, still hidden from every log, and EOF/Ctrl+C still mean a clean no-op.

When a reader session closes it prints an honest summary, in three headed records: how long it
was open, how many reads it served - and **which ones**, under `looked at:` each search term and
entry path it was asked for, how often, and which of those answers came back an error; then
`copies, per entry:` with the permission that allowed each; then `commands, per entry:` with the
exact command that was allowed. It also says the session never wrote to the vault and never read
your clipboard back. The `looked at:` record is terms and paths, never a value: a password never
enters this window, so it cannot appear in its summary either.
