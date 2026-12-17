# How it works

A self-hosted MCP server. It mirrors one or more IMAP accounts into a local
maildir with [mbsync](https://isync.sourceforge.io/), indexes them with
[notmuch](https://notmuchmail.org/), and answers tool calls from that index.
The Claude and ChatGPT apps attach over HTTPS with OAuth; Claude Code, Codex,
Cursor and Claude Desktop attach over stdio on the same machine. Any MCP
client works, so if you want full privacy you can attach one backed by a
local LLM and your mail never leaves your machine.

![How your-mail-mcp works: mail is pulled from IMAP providers into a local mirror, indexed by notmuch, and served to an MCP client through an OAuth gate, with no write path back to the providers](diagrams/how-it-works.png)

Mail only ever moves left to right in that picture. The mirror is pull-only
by configuration. The one connection the Go code makes toward a provider is
an IMAP `LIST` per account, to learn what that server calls its junk and
trash folders; it never selects a mailbox and never fetches a message.
[Security](security.md) has the full list of what the process cannot do. The
diagram source is
[`diagrams/how-it-works.html`](diagrams/how-it-works.html).

## Other email MCP servers

There are around forty email MCP servers on GitHub. Nearly all of them talk
live IMAP and ship a send path, which is the opposite of both choices this
server rests on. Two are close enough to name.

[igor47/notmuchproxy](https://github.com/igor47/notmuchproxy) is the nearest
thing that already existed, and a large part of why this one has the shape
it does. It reads a notmuch archive you keep up to date yourself, has no
write path, and takes a bearer token or full OIDC. Its query validation,
which rejects an unknown prefix with an explanation, is reimplemented here as
`validateQuery`. Two things differ: it assumes you already run mbsync and
notmuch, where this server generates the mbsync configuration, syncs every
account in parallel and discovers junk and trash over IMAP; and it has no
`account` parameter. If you already run a notmuch setup you are happy with,
notmuchproxy is the smaller thing to deploy and you should use it instead of
this.

[hgn/mcp-server-notmuch](https://github.com/hgn/mcp-server-notmuch) is stdio
only, so one client on one machine, and its handling of untrusted content is
the best in the survey. The single `render()` chokepoint here, which marks
every byte of mail text in one place so that no individual tool can forget
to, comes from its `render.py`.

The full survey, including which claims were read in source and which were
taken from a README, is in
[`research/email-mcp-landscape.md`](research/email-mcp-landscape.md).
