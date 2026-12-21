Every command that a human reads (`promote`, `reader`, `status`, `audit`, `generate`,
`stage`, `version` messages, usage) renders through one decision:

**Is this a real interactive terminal?** If yes → colored output with real structure. If
the stream is piped or redirected, `NO_COLOR` or `CI` is set, or the output goes anywhere
a machine reads it → plain text, byte-identical to earlier releases. The MCP stdio server
never renders at all — its stdout is JSON-RPC.

When those signals disagree, the order is fixed: **`NO_COLOR` always wins**. Set it to any
value and you get plain bytes, whatever else is set — that is the
[no-color.org](https://no-color.org) contract, the one spelling other tools and shells
understand, and it beats the internal switch below. `KEEPASSXC_MCP_RICH=1` asks for the
themed rendering even on a pipe; the test suite uses it to assert the *content* of a themed
screen, and it deliberately outranks `CI` (the suite runs on CI, and turning itself off there
would be a coverage hole that reports as green). It does not outrank you: if you asked for no
colour, you get no colour. A suite that wants the themed path therefore has to say so in the
child's own environment rather than inherit one — which is also why this precedence is
asserted in both directions, with and without the flag.

This is not cosmetic policy: the whole test suite, shells and log files consume the plain
bytes, and nothing in the rendering can ever change what a tool output *says*.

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
