# The tools

Eleven tools, all read-only:

| Tool | What it does |
|---|---|
| `search` | Search mail. Returns thread summaries as JSON. |
| `ids` | Return the message ids matching a query. |
| `files` | Return the maildir file paths matching a query. |
| `count` | Count the messages matching a query. |
| `show` | Show one message as JSON: headers, the plain-text body and the list of parts. An HTML body is left out unless `html` is set. |
| `thread` | Show the whole thread containing a message. Excludes junk/trash replies by default; set `include_excluded` to include them. HTML bodies are left out unless `html` is set. |
| `text` | Return the readable text of one message. HTML is converted, with its links listed at the end. |
| `folders` | List accounts, their folders, index tags, and each account's last sync and last error. |
| `refresh` | Sync every folder of one account or all accounts now, then reindex. Waits up to 20 seconds; if the pass is still running it says so. |
| `status` | Sync health per account: first-sync completion, last sync, messages indexed, errors and backoff. |
| `attachment` | One attachment or MIME part of a message, by part number from `show`. Images inline, text (JSON and XML included) as a marked block, other binaries as a signed download link. |

`search`, `ids`, `files` and `count` take a notmuch query (`from:`, `to:`,
`subject:`, `tag:`, `folder:`, `date:2026-01-01..2026-06-30`, combined with
and/or/not), an optional `account` to scope to one account, and can include
junk and trash with `include_excluded`. `folder:` needs the full name as
`folders` lists it, for example `folder:work/INBOX`. Junk and trash are discovered per
account over RFC 6154 SPECIAL-USE, so the exclusion works whatever those
folders are named and in whatever language. While an account's mirror is
still filling, these four tools prepend a note naming the account and how
many messages are indexed so far.

Attachments are listed in `show` and `thread` and served by the `attachment`
tool one part at a time: images inline up to 5MB, textual parts as marked
text, and other binaries as a short-lived signed link to
`GET /attachment/{id}/{part}` (a bearer token works there too). Without an
HTTP listener, an oversized binary is saved under `/index/attachments/` and
the tool returns the path to `docker cp`. That directory is capped at 1GB;
the oldest files go first.

A client that runs its commands in a cloud sandbox reaches the network through
an allowlist. When the host of `PUBLIC_URL` is missing from that list, the
download fails with a proxy error such as `CONNECT tunnel failed, response
403`. The tool says this next to every link and tells the model to open the
link in a browser tool or to hand it to you. To let the sandbox download the
file itself, add the host to the sites its sandbox may reach. In claude.ai
this is Settings > Capabilities > Allowed websites, where "Add a website"
takes the host. On Team and Enterprise plans an owner manages the list in the
organization settings.
