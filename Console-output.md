Every command that a human reads (`promote`, `reader`, `status`, `audit`, `generate`,
`stage`, `version` messages, usage) renders through one decision:

**Is this a real interactive terminal?** If yes → themed, colored output. If the stream is
piped or redirected, `NO_COLOR` or `CI` is set, or the output goes anywhere a machine
reads it → plain text, byte-identical to earlier releases. The MCP stdio server never
renders at all — its stdout is JSON-RPC.

This is not cosmetic policy: the whole test suite, shells and log files consume the plain
bytes, and nothing in the theme can ever change what a tool output *says*.

## The two themes

Set `"consoleTheme"` in config.json (see [Setup and Use](Setup-and-Use)).

| name         | look |
| ------------ | ---- |
| `opencode` (default) | section titles with hairline rules, dim keys, warm accent; calm, borderless |
| `strata`     | every section drawn as a titled card, green accents, squared borders |

Any other value — or none — quietly means the default. There is no custom palette:
exactly two built-in themes, so the documented screenshots always match what you see.

Color is semantic, never decorative: warnings amber, errors red, secrets-related
redactions stay visible but muted, the diff of a pending merge reads as `+`/`-` lines.
Content never depends on color — the same words arrive in the plain path.

## The human decision steps

The two moments where a human types something meaningful (confirming a merge, unlocking a
read session) are drawn as prompt boxes with the key hints next to them (`y` merge ·
`n` keep staging · Ctrl+C abort) and a standing reminder that the master password is only
ever typed there. This changes nothing about how input is read: the password prompt is
still masked, still hidden from every log, and EOF/Ctrl+C still mean a clean no-op.

When a reader session closes it prints an honest summary: how long it was open, how many
reads it served, and that it never wrote anything.
