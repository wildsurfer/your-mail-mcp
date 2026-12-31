# your-mail-mcp — v1 design

Date: 2026-08-19. Status: approved, ready for an implementation plan.

A self-hosted MCP server that exposes one or more mail accounts to any MCP client,
read-only, over authenticated HTTP. It mirrors each account to a local maildir,
indexes them into a single notmuch database, and answers queries from that index.
It cannot send, delete, move, tag or modify anything on any account.

This document is the v1 contract. Decisions already recorded in `CLAUDE.md`
(Go, notmuch over maildir, read-only, container-first) are assumed and not
re-argued here; where v1 changes one of them, it says so explicitly.

## Scope

In scope for v1:

- Remote streamable HTTP transport with OAuth 2.0 authentication.
- Multiple IMAP accounts from mixed providers, served from one index.
- Nine read tools.
- Sync and indexing inside the same process, on a timer and on demand.
- A container image and a compose file as the shipped artifact.

Out of scope for v1, listed so it does not creep in:

- Sending mail. Composing drafts. Any write to any account.
- Attachment export.
- Obtaining OAuth2 tokens from a mail provider in this process. Since
  `pass_cmd`, an external helper may supply an XOAUTH2 token to mbsync; the
  server itself never speaks the provider's OAuth2.

## Host and provider agnosticism

The container is the unit of deployment. Where it runs is a user decision the
program knows nothing about: a laptop, a home server, a VPS, a NAS. Nothing in the
code refers to a particular machine, filesystem layout or operating system.

The program makes exactly two assumptions about an account: it speaks IMAP, and it
has an `INBOX`. RFC 3501 mandates the second, so it is the one folder name that is
safe to hardcode. Folder hierarchy, delimiter convention, display language, TLS
mode and the names of the junk and trash folders all differ by server, and none of
them appear as constants in the code. There is no provider table and no
per-provider branch.

Provider-specific knowledge lives in README notes instead: that iCloud logs in
with a short name rather than a full address and throttles concurrent connections,
that Gmail needs an App Password with 2-step verification enabled and keeps a copy
of everything in `[Gmail]/All Mail`, that Dovecot servers commonly use `INBOX.` as
a prefix. These are facts a user needs while writing the config, not behaviour in
the program.

A tunnel in front of the server (Cloudflare Tunnel, Tailscale Funnel) is one
documented deployment example. It is not the architecture.

## Configuration

Process-level settings are environment variables:

| Variable | Meaning |
|---|---|
| `CONFIG` | path to the accounts file |
| `MAILDIR` | maildir root; each account gets a directory under it |
| `INDEX` | notmuch/Xapian index directory |
| `SYNC_INTERVAL` | full-sync period, default 5m |
| `SYNC_TIMEOUT` | per-account deadline for one mbsync run, default 1h |
| `OAUTH_PASSPHRASE` | the single passphrase gating consent |
| `PUBLIC_URL` | external URL, used in OAuth metadata documents |
| `LISTEN_ADDR` | address to bind, default `:8080` |
| `INIT_MIRROR` | opt-in for syncing into an empty directory that is not a mount point |

Accounts live in a JSON file, parsed with `encoding/json` so no dependency is
added. Secrets stay in the environment and are referenced by `${VAR}`, expanded at
load, or stay out of the environment as well behind a `pass_cmd` that mbsync runs
for the password:

```json
{ "accounts": [
  { "name": "work",     "host": "imap.gmail.com",   "user": "…", "password": "${WORK_PASS}" },
  { "name": "personal", "host": "imap.mail.me.com", "user": "…", "password": "${PERSONAL_PASS}" }
]}
```

Optional per-account keys: `port`, `tls` (`imaps` default, `starttls`, `none`),
`patterns` (mbsync folder patterns, default `*`), `exclude_folders`,
`auth_mechs`.

Deliberately **not** configurable, with the reasoning recorded so it is not
reintroduced by habit:

- **Pipeline depth is pinned to 1.** It caps IMAP commands in flight; iCloud
  returns `Server Busy` above that. The conservative value is correct on every
  server and costs only first-sync speed, which happens once per account. A knob
  whose safe setting is always the same is a default, not a knob.
- **`SubFolders` is pinned to `Verbatim`.** It controls the *local* hierarchy
  layout, and mbsync discovers the server's delimiter itself. The setting only
  matters when another mail client reads the same maildir, and nothing does.
- **`AuthMechs` is left unset by default**, so mbsync negotiates. The reference
  implementation pinned `LOGIN` for iCloud without evidence it was required. If
  a real server fails during testing, it comes back as a per-account key. Two
  did: Gmail and iCloud both fail on macOS, where mbsync built against the
  system libsasl2 picks a mechanism that cannot work with a password.
  `auth_mechs` on the account writes the line for that account only; every
  other account keeps negotiating.

## 1. Shape

One container, one process, two long-lived things inside it:

```
your-mail-mcp (Go, static binary)
├── HTTP        streamable MCP + OAuth endpoints
├── ticker      per account: mbsync → then notmuch new once
└── exec        notmuch --format=json, per tool call
```

No cron, no supervisor, no second container.

The image is Debian-slim carrying `isync`, `notmuch`, `w3m`, `ca-certificates` and
the binary, built multi-arch because deployment hosts vary.

**Correction to a figure in `CLAUDE.md`:** the ~20MB image estimate assumed a
server-only container. With mbsync, notmuch, Xapian and w3m included, expect
roughly 150–250MB. The static binary still means there is no runtime to install,
which was the point of choosing Go.

notmuch is invoked by executing it with JSON output, never through cgo. This keeps
the build static and decouples the binary from the installed notmuch version.
`bin/mailq` in the reference implementation is a working spec for this.

### Generated configuration

The mbsync and notmuch configuration files are generated at startup from the
accounts file into a private temporary directory the process owns and removes
on exit, rather than mounted from the host. That directory is ordinary
container filesystem, not a tmpfs: the compose file mounts none, so the file's
protection is its 0600 mode and the container boundary, nothing more. One mbsync channel
per account. The directives that constitute the read-only guarantee —
`Sync Pull`, `Create Near`, `Remove Near`, and an `Expunge` that may only be
`None` (the default) or `Near` (an account with `expunge_local` set; it
deletes only the local copy of mail already deleted on the server) — are
therefore written by the program, per channel, and cannot be edited into
something that pushes.

`Remove Near` replaced `Remove None` after a folder deleted on the server
failed every later pass of its account: mbsync keeps sync state for every
folder it has seen, and with `None` it reports a vanished one as an error on
each run. `Near` acts on the local side only, and mbsync never removes a
non-empty mailbox, so the local copy of a deleted or renamed folder stays in
the mirror with its mail. Only an empty local folder is removed.

This also removes a documented failure mode: a blank line inside a Channel block
silently turns those four directives into inert global options, and nothing
reports it.

## 2. Sync

```go
// one mutex guards every caller
func (s *Server) sync(ctx context.Context, account, folder string) (added int, err error)
```

- **Ticker.** Every `SYNC_INTERVAL`, a full pass over every account and folder,
  then one `notmuch new` for the whole database.
- **`refresh` tool.** `INBOX` only, for one account if named and otherwise for all
  of them, then `notmuch new`. An incremental INBOX pass fits inside a tool call;
  a full pass over every folder of every account does not, and the client would
  time out. `INBOX` is the only folder name the program hardcodes.
- **Failure isolation.** A failing account is logged and skipped; the pass
  continues. With six accounts, one expired password must not stop the other five.
  The error is retained and surfaced through `folders`.
- **Mutex.** Two overlapping mbsync runs on the same store produce the `near
  side box cannot be opened anymore` failure recorded in the reference
  implementation's README, so each account has its own lock and never syncs
  concurrently with itself. Different accounts are different stores and
  different connections, and sync in parallel: this replaced the original
  sequential pass after a provider-throttled Gmail connection held the global
  lock for its whole deadline and starved the other account. `refresh` of an
  account mid-sync returns "sync already running" rather than queueing, and
  the reindex stays serialised behind its own lock, because `notmuch new`
  takes the database write lock. An account that fails twice in a row is
  backed off exponentially from the sync interval, capped at an hour, so a
  provider outage or a Gmail quota lockout is retried tens of times a day
  rather than hundreds; a manual `refresh` of that account bypasses the
  backoff, because a person asking is not a ticker looping.
- **Empty-volume guard.** The question worth asking is the one the reference
  implementation asked of `/Volumes/2TB`: is the storage actually there? An empty
  directory answers it only together with two other signals.

  The first is whether the directory is a mount point, which the program
  determines by comparing its device number with its parent's. A mounted volume
  that is empty is a genuine first run and syncs with no opt-in, so the shipped
  compose path has no initialisation step. That check alone is not reliable
  inside a container, though: a bind-mounted or named volume does not always
  change device number from the container's point of view, so an actually
  missing mail volume can still look mounted.

  The second signal is a sentinel file (`mirror-exists`) written into the
  `INDEX` directory once a sync pass leaves the maildir non-empty. It lives in
  `INDEX`, a separate volume from the maildir, specifically so it survives the
  maildir vanishing: an empty maildir next to a sentinel that remembers a
  previous mirror means the mail volume went missing, not that this is day one,
  and the guard refuses regardless of what the mount-point check says. It is
  checked first, being the stronger evidence of the two.

  Only once both signals come back negative — no sentinel, and not a mount
  point — does the remaining case get refused: a plain empty directory, equally
  a fresh maildir and a path whose volume was never mounted, since syncing into
  it re-downloads every account into a directory that vanishes the moment the
  mount appears. `INIT_MIRROR=1` overrides all of this for an operator who
  really does want to start over in an ordinary directory. A maildir that
  already holds anything is an existing mirror and is never questioned.

  Residual gap: if the maildir and the index vanish together — the whole data
  volume gone, not just the mail one — the sentinel disappears with it and this
  still reads as a first run. There is no signal left inside the container to
  catch that case.

  An earlier version of this spec used a marker file inside the maildir itself
  plus a mandatory flag on every first run. That threw away the signal: a
  marker inside the same volume it is meant to detect the loss of cannot
  distinguish "never initialised" from "volume missing", so the flag existed
  only to paper over the ambiguity, and every operator paid a two-step first
  run for it. The sentinel above avoids that by living on the other side of the
  volume boundary, in `INDEX` rather than in the maildir, and by being a second
  signal alongside the mount-point check rather than a replacement for it, so a
  genuine first run still needs no flag.

- **Timeouts and throttling.** Every sync has a deadline. Provider throttling is
  logged and left for the next tick, never retried in a tight loop.

### SPECIAL-USE discovery

Folder names are not portable across servers or languages — Junk is Spam,
Papierkorb, Corbeille, Papelera, Корзина, and Gmail localizes inside its `[Gmail]/`
prefix too. A name list cannot be correct for a set of accounts in several
locales.

At startup, and per account, the server issues one IMAP `LIST` and reads the
RFC 6154 attributes, caching which mailbox is `\Junk` and which is `\Trash`
whatever its display name. The request retries as a plain `LIST` when the
extended `RETURN (SPECIAL-USE)` form is rejected — iCloud advertises the
capability and then refuses that syntax with a parse error, while its plain
`LIST` still carries the attributes.

A configured `exclude_folders` wins outright. Otherwise the exclusion set is
the union of the advertised attributes and the built-in list of common
English folder names, deduplicated. The tiers were originally exclusive, and
live iCloud showed why that loses mail it should not: its `LIST` marks only
`\Trash`, so a one-entry attribute list won its tier and the folder named
Junk stayed searchable.

Each mailbox name is translated from the server's own hierarchy delimiter —
which the `LIST` response for that mailbox carries, and which is server- and
namespace-specific (Dovecot's `.`, as in `INBOX.Trash`, is the common
non-`/` case) — to the `/` a maildir path and a `folder:` query both use. A
name returned verbatim never matches what `SubFolders Verbatim` actually
wrote to disk on such a server, so the translation runs before the name is
cached or excluded.

This is the one place an IMAP client exists in the process. Its consequences are
stated in section 5.

## 3. Tool surface

Eleven tools: the eight from the reference `mailq`, mapped one to one, plus
`refresh`, `status` and `attachment`.

| Tool | Arguments | Returns |
|---|---|---|
| `search` | query, account?, limit, offset | thread summaries (JSON) |
| `ids` | query, account? | matching message ids |
| `files` | query, account? | maildir paths, container-internal |
| `show` | id, html? | one message, headers and body, as JSON |
| `thread` | id, html?, include_excluded? | the whole thread, as JSON |
| `text` | id | headers and readable body, HTML converted through w3m |
| `count` | query, account? | integer |
| `folders` | — | accounts, their folders, tags, last sync, last error |
| `refresh` | account? | number of new messages |
| `status` | — | sync health per account: first-sync completion, last sync, messages indexed, errors, backoff |
| `attachment` | id, part | one MIME part: image inline, text marked, other binaries as a link |

`show` and `thread` leave HTML bodies out unless `html` is set. Measured on
200 recent messages of a real inbox, HTML markup was about nine tenths of
what these two tools returned: the median `show` result was 34 KB with HTML
and 3.5 KB without, and 59 of the 200 did not fit in one 64 KB page. A
message that also has a plain part usually carries the same text there, and
`html` is the way to the markup when it does not. A message with only an
HTML body shows its headers and its parts with no body text. So a reply
that left an HTML body out starts with a server note, outside the untrusted
block: where a message shows no body text, or only part of it, call `text`
for it, and if that returns no more, set `html`. `search` still matches words
in HTML bodies, because notmuch indexes them either way.

`text` returns the headers, the plain bodies with their part numbers, the HTML
bodies converted through w3m, and then files, invites and a list of the other
parts. Files come last because a log can fill a whole page. A forwarded message
starts with its own part number and headers. Where a `multipart/alternative` holds the same text as plain text and as HTML, only the
converted HTML is returned. Of 607 such messages from December 2026, 38 had a
plain version with less than half the words of the HTML, often one sentence or
a request to open the message in a browser, and others had wrong amounts or
style sheets in it. The plain version is returned instead when it has at least
twice as much text, because some newsletters put only a preview into the HTML,
and when the HTML has no text or w3m fails. Text here means letters, digits and
symbols. Addresses do not count, because one tracking link can be longer than a
whole message, and neither does punctuation. A plain version with style rules
or tags in it never wins by length: one support desk puts over 2 KB of CSS in
front of every answer. Each `multipart/alternative` picks its own version, so a
forwarded message has no say in the one around it. The text of the HTML is
counted before the conversion, without comments, style sheets, scripts and the
title, so that one w3m run is enough. With no plain version, a w3m failure returns the markup.
Which parts are versions of each other is read from the MIME structure in
notmuch's JSON, never from the body text, because a sender can type anything
there. Links in the converted text are numbered, and their addresses stand in
one list after the last body. w3m drops the text of nested tables after about the
hundredth, and mail uses tables for layout, so the rows of layout tables become
blocks and their cells words on one line. A table counts as data when it has no
other table inside and at least two of its rows have text in two cells or more.
A table that only wraps one value does not count as a table inside.
It keeps its columns, and each cell starts with a `|`: without that an empty
cell cannot be seen, and a credit reads like a debit. Images without a
description are left out. An `<hr>` becomes `---`, because w3m draws it over the
whole page, about 6 KB each. The padding w3m adds is cut: spaces at the end of a
line, runs of spaces longer than 64, and repeated blank lines. Shorter runs
stay, because they show the levels of a quoted reply.

Four rules apply to all of them, each implemented in exactly one place so no
individual tool can forget it:

- **Untrusted-content markers.** Every body, subject and sender line that reaches
  the model passes through one `render()` chokepoint that wraps it. The server
  reads attacker-chosen text as its normal operation; this is the most effective
  structural defence available.
- **Query validation before notmuch sees the query.** Unknown prefixes and
  nonexistent tags are rejected with an explanation. Without this, a typo and an
  empty mailbox are indistinguishable, and the model confidently reports that no
  such mail exists.
- **Size caps.** Bodies are paginated with an explicit `truncated` flag and a byte
  offset. A page ends on a character boundary, never inside a multi-byte
  character. `search` has a modest default limit. Context window is the real
  constraint on mail tools.
- **Exclusions.** The junk and trash folders identified per account are kept out of
  search by default and can be included per call. The most adversarial mail should
  not reach the model by accident.

### Accounts in queries

One notmuch database covers every account. `mail_root` is `$MAILDIR` and each
account occupies a top-level directory under it, so folders read `work/INBOX` and
`personal/Archive`. The optional `account` argument becomes a `path:<name>/**`
clause; omitting it searches everything. One helper function, no extra tools.

This is the arrangement the landscape research recommends: multi-account belongs
to the sync layer, and the index handles the rest without a connection pool, a
credential broker or a per-provider quirk matrix inside the server.

A consequence worth knowing: notmuch keys messages by Message-ID, so mail
addressed to two of your accounts is one message with two files. A search scoped
to `work` can therefore return a message that also lives in `personal`, and
`files` returns both paths. This is correct, and it looks surprising the first
time.

### Folders and status

`folders` enumerates the maildir on disk — every directory holding `cur`, `new`
and `tmp` — and returns the names in the exact form a `folder:` query needs,
grouped by account, alongside the tags in the index, each account's last
successful sync and its last error. A broken account is therefore visible without
reading logs. The reference `mailq` returned tags alone under this name, which
answers nothing when the layout is unknown.

Attachments are listed by filename, media type and size in `show` and `thread`,
and served one part at a time by the `attachment` tool. Serving was excluded
from the first release; it was added after real use showed the listing alone
answers no question a reader actually has. The risks the exclusion guarded are
handled structurally instead: a 5MB cap bounds the context cost of images,
which are the one binary type a model can actually read, and they return as
typed image content whose tool schema names them attacker-authored data.
Textual parts — text/*, JSON, XML, message/rfc822 — pass through `render`
like all other mail text. Every other binary returns only a signed download
link: an inline blob spends megabytes of context on bytes no client renders,
which real use showed is the worst of both worlds.

Parts over the cap cannot travel through model context at all, so the server
also serves raw attachment bytes at `GET /attachment/{id}/{part}`, outside
the MCP content path. The endpoint accepts a bearer token, or an HMAC-signed
link scoped to exactly one part and valid for 15 minutes, which the
`attachment` tool returns in place of an oversized part. The signing key is
generated per process; a restart invalidates outstanding links.

A link is only useful to a client that can reach the server's host. A cloud
client's sandbox goes through a network allowlist, and real use showed what
happens when the host is missing from it: the download fails with a proxy
error, and the model then stops asking for attachments in that conversation.
So every reply that carries a link also carries a short piece of advice: what
the failure looks like, to open the link in a browser tool or hand it to the
user, and which host the user can add to the allowlist. The advice is server
text, so it is a content item of its own in front of the untrusted block,
like the mirror note, and it quotes nothing from mail.

## 4. Authentication

Claude's connector documentation makes OAuth 2.0 with Dynamic Client Registration
the supported path across every surface, and rules out a machine-to-machine
`client_credentials` grant: every connection requires user consent. A fixed bearer
token via `static_headers` exists but is beta and administrator-scoped, so it is
not the basis for v1.

The resource-server half is implemented directly rather than through the Go SDK's
`auth` package: bearer verification, the 401 shape and both metadata documents are
about twenty lines of standard library (`requireBearer` and `handlePRMetadata` in
`main.go`/`oauth.go`). The 401 shape and the `resource` field are the two things
Claude's connector flow is most sensitive to, and writing them directly keeps them
visible and free of version coupling to the SDK's `auth` package. The SDK is still
used for MCP itself. The authorization-server half is ours, as before.

```
GET  /.well-known/oauth-protected-resource     handlePRMetadata, RFC 9728
GET  /.well-known/oauth-protected-resource/mcp handlePRMetadata, path variant Claude probes first
GET  /.well-known/oauth-authorization-server   RFC 8414 metadata
POST /register                                 DCR, RFC 7591, JSON body
GET  /authorize                                passphrase form and consent
POST /authorize                                verify, issue authorization code
POST /token                                    code and refresh grants, form-urlencoded
POST /mcp                                      protected by requireBearer
```

Requirements taken directly from the documentation, all mandatory:

- Metadata advertises `code_challenge_methods_supported: ["S256"]` and a
  `registration_endpoint`.
- `/token` parses `application/x-www-form-urlencoded`; `/register` parses JSON.
  They need different body parsers.
- Refresh tokens rotate, because DCR registers Claude as a public client. The new
  refresh token is returned in the same response that invalidates the old one.
- A dead refresh token returns `invalid_grant`, not a custom code.
- Redirect URIs accepted: `https://claude.ai/api/mcp/auth_callback` for the hosted
  surfaces, and loopback (`localhost` and `127.0.0.1`) with the port component
  ignored, for Claude Code.
- The protected-resource metadata `resource` field must match the server URL
  exactly as the user enters it, which is what `PUBLIC_URL` is for.
- Every endpoint answers well inside 10 seconds.

**Client ID Metadata Documents** are accepted alongside DCR: a URL-shaped
`client_id` is resolved by fetching the document it names, checking the
document's own `client_id` equals that URL, and using its redirect URIs, with
nothing persisted. The fetch happens before any authentication, so it runs
behind an SSRF guard that resolves the host itself, refuses loopback, private,
link-local and CGNAT addresses, and dials the checked IP directly. Claude
prefers CIMD over DCR when the metadata advertises it, which keeps the
registered-client store from growing with every connection.

**Consent** is a single page: one passphrase field checked against
`OAUTH_PASSPHRASE` in constant time, with a delay after a failed attempt. No
session, no user table, no cookie. The form posts and the authorization code is
issued in the same request. One passphrase gates the whole server; accounts are
not separate identities.

**Storage** is one JSON file, mutex-guarded and fsynced, holding registered clients
and refresh tokens — a handful of records for a single user. Access tokens are
random, in memory, and expire in an hour. Authorization codes are in memory with a
sixty-second TTL. A restart drops access tokens, the client receives a 401 and
refreshes, which is the documented client behaviour anyway. No SQLite, no JWT
library, no key management.

## 5. What is absent, and why that is the security model

Nothing in the process can write to any account. mbsync is configured pull-only by
a file the program generates, and there is no other component that sends, deletes,
moves, flags or appends.

**The one piece of IMAP code is the SPECIAL-USE discovery in section 2.** It opens
a connection, issues `LIST`, reads folder attributes and closes. It never fetches a
message, and the client object does not escape the function that creates it — the
call returns folder names and nothing else. This is a real reduction from "no IMAP
client exists" to "a LIST-only client exists behind one function", and it is the
price of correct junk and trash detection in every language. It is worth stating
plainly rather than discovering later.

That makes `CLAUDE.md`'s principle load-bearing rather than automatic. When
drafting arrives in v2: all mutation behind a single interface, a constructor
returning a refusing implementation when the send flag is unset, the sending type
unexported and obtainable only from that factory.

Against prompt injection the structural defences are: no send path, no delete, no
move, no tag, no attachment export, untrusted-content markers applied at one
chokepoint, and each account's junk and trash kept out of search. An injected
instruction has nothing in the process to reach for.

On the network, the server binds `LISTEN_ADDR`, which defaults to all interfaces
inside the container. Exposure is decided by how the container is published and by
whatever the operator puts in front of it, not by the program. Deployments fronted
by a tunnel can additionally restrict ingress to Anthropic's published egress
range, `160.79.104.0/21`.

On credentials, account passwords are supplied in the process environment and
referenced from the accounts file, or obtained by a per-account `pass_cmd` that
mbsync executes at connect time (`PassCmd`), which keeps them out of both the
environment and the generated configuration. The README states this plainly,
along with the consequence for the environment path: passwords there are visible
to anything that can read the container's environment, and protection at rest is
the host's responsibility. No claim of encryption at rest is made.

## 6. Repository, tests, build order

Five Go files, flat, no internal tree:

```
main.go       environment, accounts file, wiring, ticker
mcp.go        the eleven tools, the render() chokepoint
notmuch.go    exec wrapper, JSON passthrough, query validation, account clauses
sync.go       generated configs, mbsync, notmuch new, mutex, guards, SPECIAL-USE
oauth.go      authorization-server endpoints, JSON store
Dockerfile
compose.yaml
README.md
```

Tests use `testing` from the standard library and nothing else. Five that matter:

1. Query validation rejects unknown prefixes and nonexistent tags.
2. `render()` wraps every path by which content reaches the model.
3. PKCE S256 verification, and refresh-token rotation invalidating the old token.
4. The sync mutex prevents overlapping runs, and one failing account does not stop
   the others in the same pass.
5. End to end over `httptest`: register, authorize, token, `tools/call`, against
   two fixture accounts indexed into a temporary directory — which also covers
   account addressing and the shared-Message-ID case.

The fixture maildirs are created by the test setup, so a fresh clone builds and
tests with no mail account and no credentials. SPECIAL-USE discovery is not unit
tested, because a fake IMAP server costs more than it returns; it is verified
against real Gmail and iCloud accounts during phase 2.

Build order, each phase independently useful:

1. notmuch wrapper and the eight read tools, multi-account from the start, against
   the fixture maildirs. This phase runs over stdio as a development harness only;
   stdio is not a shipped transport.
2. Sync: generated configs, ticker, `refresh`, mutex, failure isolation,
   empty-volume guard, SPECIAL-USE discovery. Verified against real Gmail and
   iCloud accounts.
3. Container image and compose file, multi-arch.
4. OAuth authorization server and streamable HTTP.
5. Deployment documentation, including a tunnel as one worked example.

The largest risk, the authorization server, lands after the server already works,
so it never blocks a usable build.

## 7. Amendment, 27 August 2026: stdio, one process, fresh mail first

This section supersedes the build-order note above that stdio is not a shipped
transport, and the parts of sections 2, 3 and 4 it names. Everything in
sections 5 and "Invariants" is unchanged.

### One process, two subcommands

The container is the whole system: sync, index and every client interface
live in one process. `serve` is the daemon. It syncs on the ticker, listens
on a Unix socket at `/tmp/your-mail-mcp.sock` for local clients, and opens the
HTTP listener only when `PUBLIC_URL` is set. The socket stays off every mounted
volume: Docker Desktop's file sharing cannot bind a Unix socket on a host
directory, and `docker exec` sessions share the container's `/tmp`. Without `PUBLIC_URL` there is no
listener and no OAuth; with it, `OAUTH_PASSPHRASE` is required as before.

`stdio` is how a local client attaches. If the socket exists, it copies
stdin and stdout to the socket and nothing else: a bridge, not a server. If
the socket does not exist, it runs the daemon in-process and serves stdin as
one more session, exiting on EOF. So `docker exec -i <container>
your-mail-mcp stdio` attaches to a running stack, and a bare `docker run -i
<image>` works with no configuration at all. The image's default command is
`stdio`; compose sets `command: serve`.

Every socket connection is one MCP session on the same server object, so
stdio and HTTP expose the same tools and share the same syncer. The auth
boundary for the socket is Docker itself: reaching it means running a process
inside the container.

A missing or empty accounts file is legal. The server starts, every tool
answers, and `status` says how to configure accounts. HTTP mode keeps this
behaviour too.

Local HTTP with OAuth on loopback, README case 1, is retired in favour of
`stdio`. HTTP exists for remote clients.

### `refresh` is the scheduled pass, pulled forward

`refresh` runs the same full incremental pass the ticker runs, over every
folder, for one account or all, then reindexes. It waits up to 20 seconds. If
the pass finishes inside that, it returns the new-message count. If not, it
returns that a sync is in progress, when it started, and how long the last
pass took, and hands back. A `refresh` that arrives while a pass is running
joins it instead of starting another. A successful `refresh` resets the
ticker so the next scheduled pass lands one interval later. The INBOX-only
branch is removed; there is one kind of pass.

An account in backoff is skipped by a scheduled pass and by `refresh` with
no account, and the response names it and its retry time. `refresh` with a
named account bypasses backoff: a refused attempt costs the provider nothing,
and a named request means now. A `SYNC_TIMEOUT` expiry is interrupted
progress, not a refusal, and does not count toward backoff.

`status` gains three fields per account: whether a pass is running, when it
started, and the last pass's duration.

### Fresh mail first

Each account gets two mbsync channels into two local paths. `recent` covers
INBOX only with `MaxMessages 1000` and `ExpireUnread yes` (without which mbsync
skips any mailbox holding more unread messages than the cap, as a real INBOX
does on day one), so it fetches the newest thousand UIDs
and ignores the rest: minutes, not weeks. `full` covers every folder. They
run as two mbsync invocations in that order inside the account's goroutine; a
failure of `recent` is logged and does not stop `full`. notmuch
merges duplicates by Message-ID, so a message reached by both channels is one
message in every result. Once an account is complete, `recent` is skipped on
every later pass and its store is deleted: `full` then covers everything it
could, so the store's files are pure duplicates, and the extra login per pass
would buy nothing. That deletion is the only place the program removes mail
files, and the only path it is ever given is the account's own `-recent`
store. `MaxMessages` expiry touches the near side only, and under the default
`Expunge None` never deletes a file; the read-only directives are unchanged
and apply to both channels.

An account is `complete` once its `full` channel has exited 0 without hitting
`SYNC_TIMEOUT`. Set once, never unset, and recorded as a per-account marker
file in `INDEX` — the mirror-exists trick — so a restart does not rerun
bootstrap against a finished mirror. Progress before that is the account's
indexed message count, which `status` already reports. mbsync prints its
pulled/total counter only to a console, and a remote total would need
`STATUS` or `SELECT`; the `LIST`-only invariant stands.

While any account in a query's scope is not complete, `search`, `count`,
`ids` and `files` prepend one line naming the account and its indexed
count, so the model knows older mail may be missing. This is server text,
not mail text, and does not pass through `render`.

### Attachments over the socket

A socket session has no HTTP endpoint to sign a link for. An oversized binary
part is written to `INDEX/attachments/<id>-<part>` with mode 0600, and the
tool returns the path and the `docker cp` line that fetches it. The bytes
reach a shell, never the model. When HTTP is up, the signed link is
returned instead.

### Verification

The live test gains one case: `docker run -i` of the shipped image with no
environment answers `tools/list`. That is the property every directory
checks. The live test proves the `recent` channel runs against a real IMAP
server — through its success log line, since the store it fills is deleted
again once `full` covers it — and that this deletion happens in the shipped
container. It does not exercise the `MaxMessages` cap: its
server seeds a handful of messages, so a thousand-message boundary cannot be
reached there. The cap's behaviour rests on the mbsync manual until a real
account's recent maildir exceeds it.

## 8. Amendment, 30 December 2026: sign-in with a mail provider

This section supersedes the scope line that keeps XOAUTH2 and provider tokens
out, the `AuthMechs` paragraph in "Configuration", and the parts of sections 2,
4 and 5 it names. The read-only guarantee of the mirror is unchanged: mbsync
still runs `Sync Pull`, and the Go code still sends no IMAP command that
changes a mailbox.

### Why

Microsoft 365, Outlook.com and Hotmail accept no password over IMAP. Their
servers answer `LOGINDISABLED` and offer only `AUTH=XOAUTH2` (checked on
`outlook.office365.com:993` and `imap-mail.outlook.com:993` on 30 December
2026). A user of those mailboxes can't use this server at all today, except
through the helper example in `examples/oauth2/`, which asks them to register
an app in Microsoft Entra and run a Python script by hand.

The goal is that a Microsoft mailbox takes about as much effort as a Gmail one:
one entry in the accounts file and one sign-in in a browser.

### Goals, non-goals, anti-goals

Goals:

- A user of Outlook.com or Hotmail signs in with no step in Azure.
- A user of Microsoft 365 signs in the same way when their company allows it,
  and gets a clear next step when it does not.
- Password accounts keep working exactly as before.
- A second provider can be added later as data, without a new flow.

Non-goals for this release:

- Gmail sign-in. Google's terms do not allow credentials embedded in
  open-source projects, and app passwords work. It is decided after 0.8.0.
- iCloud sign-in. Apple's OAuth for mail is a closed pilot.
- Microsoft publisher verification.
- Encryption of secrets on disk.
- Microsoft Graph. Its read-only mail permissions are blocked for normal users
  by the same default consent policy as IMAP, and it would need a second sync
  engine that stores state in the mailbox.

Anti-goals, which make the feature a failure even if it works:

- An MCP tool that can attach or change a mailbox.
- A password account that stops logging in after the upgrade.
- A sign-in that reports success and then fails at the first token renewal.
- Docs or UI that promise work accounts sign in without their admin.

### Approaches considered

1. **Bring your own token helper** (PR 25). The server stays unaware of OAuth
   and `pass_cmd` runs an external script. It works, and it stays available.
   It was rejected as the main path because the setup is too hard for a normal
   user, junk and trash folders have to be typed by hand, and a dead token
   gives no warning.
2. **Microsoft Graph.** Rejected for the reasons under non-goals.
3. **Sign-in inside the server, IMAP with XOAUTH2.** Chosen. mbsync and the
   whole mirror stay as they are, and only the way of logging in changes.

Inside the chosen approach, three ways to supply the app registration were
weighed: a registration owned by this project, a registration made by each
user, and the client ID of Thunderbird, which Microsoft's default policy lets
through. The project's own registration is the default, with an operator
override. Thunderbird's ID is another project's identity and is not built in
or suggested.

### The app registration

One registration named "Your Mail MCP", for work and personal accounts
(`signInAudience` `AzureADandPersonalMicrosoftAccount`), as a public client
with no secret. Its client ID is a constant in the code. The registration
names `docs/privacy.md` as the privacy statement, `LICENSE` as the terms and
the repository as the home page.

The registration lives in a free Entra tenant that is kept for the life of the
project. It must not live in a paid test tenant: when a tenant is deleted, its
client ID stops working for every user.

Unverified on 30 December 2026: that a free tenant keeps an app registration
with no paid subscription. Microsoft's forum answers say so, and the official
quickstart lists an active Azure subscription as a requirement. This is
confirmed from Microsoft's own pages before the registration is created.

### Provider entry

Everything specific to a provider is one value in the code:

| Field | Microsoft |
|---|---|
| IMAP host and port | `outlook.office365.com`, 993, TLS |
| authority | `https://login.microsoftonline.com/<tenant>/oauth2/v2.0` |
| default tenant | `common` |
| scope | `https://outlook.office.com/IMAP.AccessAsUser.All offline_access openid profile` |
| flows allowed | device code, authorization code with PKCE |
| redirect for the pasted flow | `http://localhost` |
| built-in client ID | the project's registration |

A later provider is a second value. There is no plugin interface.

Two items are verified by hand before release, and the table changes if they
fail:

- `outlook.office365.com` accepts XOAUTH2 for a personal account.
- A personal account signed in through `common` survives its first token
  renewal. One Graph-based server documents that such tokens are rejected and
  that personal accounts need `consumers`. Thunderbird uses `common`. If the
  test fails, the server picks `consumers` for the pasted flow and the device
  flow after reading the account type from the first sign-in answer, or asks
  for it in the accounts file.

### Accounts file

```json
{ "name": "work", "provider": "microsoft", "user": "name@company.com" }
```

`provider` fills in host, port, TLS and the login mechanism. `password` and
`pass_cmd` are refused together with `provider`. Optional keys `client_id` and
`tenant` override the built-in values, for a company whose admin registered an
own app. `tenant` accepts `common`, `consumers`, `organizations` or a tenant
ID. Accounts without `provider` are unchanged.

### The two flows

**Device code** is the default. The server asks Microsoft for a code, shows
the user the code and Microsoft's address, and polls until the user has
finished or the code has expired.

**Authorization code with PKCE and a pasted address** is the fallback. The
server shows a long sign-in link whose return address is `http://localhost`.
After the sign-in the browser lands on an address that does not load. The user
copies that address and gives it to the server, which checks `state`, takes the
`code` and exchanges it with the PKCE verifier.

Device code is shown first, and the pasted flow is always one visible step
away. The server can't be relied on to notice a refusal by itself. In the
device flow Microsoft is expected to show "Need admin approval" or a policy
block in the user's browser, while the server keeps getting
`authorization_pending` until the code expires. That expectation comes from
memory of Entra and is unverified. So the screen with the code also says, in
plain words:

- "Microsoft says an admin has to approve": this is a setting of the user's
  company. Below it is an admin consent link built from the domain of `user`
  (`https://login.microsoftonline.com/<domain>/v2.0/adminconsent?client_id=...`)
  and a short text to forward. `docs/` gets a page written for admins.
- "Microsoft says you can't sign in this way": a button starts the pasted
  flow for the same account.

Where an answer does reach the server, it is used: an expired or declined
code, and every error that the pasted flow returns in the copied address,
`consent_required` among them, gets its own message.

**A sign-in is complete only after an IMAP login.** With the new access token
the server runs the SPECIAL-USE discovery for that account: `AUTHENTICATE
XOAUTH2` with `user` from the accounts file, then `LIST`. The refresh token is
saved only if that works. This one check replaces a comparison of token
claims, which would refuse work accounts whose sign-in name differs from the
mailbox address:

- A token of another account fails the login. The message names who signed
  in, from the ID token's `preferred_username`, and what the accounts file
  says.
- A Microsoft account with no mailbox, and a mailbox with IMAP turned off,
  fail here too. Each gets its own message, with the step that fixes it. They
  must not look like a wrong password. The exact server answers for these
  cases are collected in the hand tests, and until then the message shows
  Microsoft's own text under a plain explanation.

### Where the user signs in

**A page, `GET /accounts`, when the HTTP listener is on.** It is the second
page the server has. It follows the consent page's rules: no cookie, no
session, no user table, framing refused, the constant-time passphrase check
and the delay after a failed attempt.

- `GET /accounts` shows one passphrase field.
- `POST /accounts` with the right passphrase creates a page token: random,
  held in memory, valid for fifteen minutes. The answer lists each account
  that has a `provider`, with its state and a "Sign in" or "Sign out" button.
  Every button is a form with the page token in a hidden field. The
  passphrase is never written into a page. A request that changes something
  needs a valid page token, which another site can't know, so there is no
  ambient authority to abuse.
- Starting a sign-in creates a pending record in memory with a random
  identifier and the lifetime of Microsoft's device code. The answer page
  shows the code, a link to Microsoft, the two plain-word notes above and the
  state, and reloads itself from `GET /accounts/pending/<id>`. The identifier
  is the only authority that address needs, it shows no secret, and it dies
  with the record.
- The pasted flow posts the copied address to
  `POST /accounts/pending/<id>`.

**A command, `your-mail-mcp login <account>` and `logout <account>`**, for
installs with no HTTP listener. It prints the same code, link and messages to
the terminal and waits. It is run with `docker compose exec`.

**No MCP tool starts, completes or removes a sign-in.** `status` gains, for
each account with a `provider`: signed in or not, the signed-in address, when
the sign-in was last renewed, and when it needs action, the page address if
the server has one and the command otherwise. This is server text in a content
item of its own, outside the untrusted-content wrapper, like `mirrorNote`.

### The token file

`provider-tokens.json` in the index directory, mode 0600, written with the
same write-to-temp, fsync and rename as `oauth.json`. It holds, per account,
the refresh token, the signed-in name and the time of the last renewal.
Renewal uses the tenant that the account has in the accounts file, or the
provider's default.

All reads and writes go through one function that takes an exclusive `flock`
on a lock file beside it and reads the file again inside the lock before
changing it. The daemon and the `login` command are separate processes, and
Microsoft may hand back a new refresh token at any renewal, so a writer must
never work from a copy it read earlier.

Sign-out removes the account's entry. The docs say that this does not cancel
the token at Microsoft, and link the page where the user removes the app from
their account. The docs also say that a backup of the index volume contains
the file.

### How the token reaches mbsync and the `LIST`

The daemon is the only process that renews tokens during normal running.
Before each mbsync run for an account with a `provider`, under the existing
sync mutex, it makes sure an access token with at least ten minutes of life is
in a file in the private configuration directory, mode 0600, one file per
account. mbsync runs `PassCmd` again at every login and does not reconnect
inside a run (`ensure_password` and the reset after authentication in isync's
`drv_imap.c`, read on 30 December 2026), so a fresh file at the start of each
run is enough. Whether Exchange Online ends an open IMAP session when its
access token expires is unverified. If it does, a first sync longer than the
token's life fails part way, and the next pass continues from where mbsync
stopped.

The generated mbsync configuration for such an account has
`AuthMechs XOAUTH2` and a `PassCmd` that prints that file. mbsync never sees
the refresh token, and no subprocess renews anything.

SPECIAL-USE discovery uses the same access token. It authenticates with
`AUTHENTICATE XOAUTH2` through the library's `Authenticate` call, with a small
type of our own that produces
`user=<address>^Aauth=Bearer <token>^A^A`. The library's parameter is an
interface with two methods, so the type needs no import and the module list
stays at two direct dependencies (checked against `go-imap/v2`
`v2.0.0-beta.10` and its `go-sasl` on 30 December 2026). The existing
redaction of `AUTHENTICATE` data in logs covers it.

When renewal fails for good, the account's pass fails with one clear log
line, other accounts continue and `status` says a sign-in is needed. Tool
results that include that account get a new server note, a content item of
its own beside `mirrorNote`: the account has not synced since a given time
and needs a sign-in. Password accounts get no such note. Nothing local is
deleted.

### `AuthMechs` is always written

The image gains `libsasl2-modules-kdexoauth2`, because mbsync can't offer
XOAUTH2 without it. With the plugin present, an unset `AuthMechs` lets the
login library pick XOAUTH2 for any server that offers it, and Gmail, iCloud
and Fastmail all do. A password then fails. Section "Configuration" already
records the same failure on macOS, where the system library has the plugin.

So the generated configuration always names the mechanisms:

| Account | Line |
|---|---|
| has `auth_mechs` | the operator's list, as today |
| has `provider` | `AuthMechs XOAUTH2` |
| `tls: none` | `AuthMechs LOGIN`, as today |
| any other password account | `AuthMechs PLAIN LOGIN` |

`PLAIN` is what the docs already prescribe for Gmail and iCloud on macOS.
`LOGIN` stays in the list for servers that offer no SASL mechanism. This line
changes the login of every existing account, so the release needs the live
test green and a sync of real iCloud and Gmail accounts on the release image.
If mbsync treats the two-name list differently from what its manual says, the
value changes before release and this table with it.

### What section 5 now says

Three statements in section 5 change, and they are restated here in full:

- **The process holds a credential that can write.** Microsoft has no
  read-only scope for IMAP, and its consent screen says "read and write". No
  code path uses that power: mbsync is still generated pull-only, and the Go
  IMAP code still sends only `LIST`. The guarantee is now the code and the
  generated configuration, where before it was also the absence of any
  capable credential. A stolen token file gives its holder write access to
  that mailbox until the user removes the app at Microsoft.
- **The process makes outbound HTTPS requests to the provider's sign-in
  host**, `login.microsoftonline.com`, and to nowhere else. They carry the
  client ID, the device or authorization code, and the refresh token. No mail
  content is sent.
- **The one piece of IMAP code now sends `AUTHENTICATE XOAUTH2` before its
  `LIST`** for accounts with a `provider`. It still selects no mailbox and
  fetches no message, and the client object still does not leave the function.

The line in "Scope" that puts obtaining provider tokens out of scope is
withdrawn.

### Order of changes

1. PR 25 merges first, described as a helper that the user brings. It edits
   the scope line this section withdraws, and merging it first avoids a
   conflict.
2. This amendment merges alone, before any code.
3. The app registration is created, with the test accounts.
4. A throwaway script, kept out of the repository, runs both flows against
   real accounts and records what Microsoft answers: to the device code poll
   when an admin has to approve and when policy blocks the flow, to IMAP for
   an account with no mailbox, and to a renewal of a personal account's token
   through `common`. The provider table and the messages in this section are
   corrected from those answers before the implementation plan is written.
5. The implementation follows in one pull request. `CLAUDE.md` changes in
   that pull request, when its statements about `AuthMechs`, the IMAP code and
   the layout become true.

### Verification

Unit tests run the two flows, the renewal and the error answers against an
`httptest` server that plays Microsoft, and check every row of the
`AuthMechs` table in the generated configuration. The live test keeps proving
password accounts on the shipped image, now with the plugin installed.

The live test can't reach Microsoft. Before the tag, these are done by hand
on a pre-release image and written up in `docs/reviews/`:

- Outlook.com: sign-in by device code, first sync, a renewal after the access
  token has expired, junk and trash found by discovery.
- A Microsoft account with no mailbox: the message is the right one.
- Microsoft 365 as the tenant's admin: the consent link, then sign-in.
- Microsoft 365 as a normal user in a tenant on Microsoft's default policy:
  the "admin has to approve" message and link.
- A tenant that blocks device code, if one is available: the pasted flow.
- Real iCloud and Gmail password accounts: still syncing.
