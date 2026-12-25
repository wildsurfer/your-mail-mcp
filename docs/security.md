# Security

Read this before you point it at a mailbox you care about.

**It cannot write.** The generated mbsync configuration for every account
carries `Sync Pull`, `Create Near`, `Remove Near` and `Expunge None` (or,
for an account with `expunge_local` set, `Expunge Near`, which deletes local
files only), and the program writes that file itself, so nothing in it can
be edited into a push. `Remove Near` acts on the local side only: when a
folder is deleted or renamed on the server, its local copy stays with all
its mail, and only an empty local folder is removed.
The only IMAP operation in the Go code is `LIST`, issued per account at
startup and hourly to find the junk and trash folders; an account with
`exclude_folders` set by hand skips even that. The process has no path that
sends, deletes, moves or tags a message, and nothing in it holds write
access to any account.

**Deleted mail stays in the mirror.** Mail you delete on the server is kept
on disk and hidden from search through notmuch's `deleted` tag. Set
`expunge_local: true` on an account to physically remove those local copies
instead. The account is still never written to, but the mirror then stops
being a backup: whatever disappears remotely disappears locally on the next
pass.

**How proven this is.** I run it with three real accounts: one iCloud and two
Gmail. Other people run it too, and they have reported bugs and sent fixes.
No independent security expert has checked the code yet.

**Passwords are plain text inside the container.** Account passwords come
from the environment and are written at startup into a generated mbsync
configuration at file mode `0600`. That file is not encrypted. Anything that
can read the container's environment, or that file, can read them. An
account configured with `pass_cmd` instead keeps the secret in whatever the
command reads — a Docker secret, a keychain — and the environment and the
generated file hold only the command; the process still receives the
password in memory for the one IMAP `LIST` it performs itself. Disk
encryption, who can exec into the container and access to the host are the
operator's responsibility; the server makes no claim of encrypting
credentials at rest.

**One passphrase, one consent.** `OAUTH_PASSPHRASE` is checked in constant
time and gates the whole server with a single shared secret. It is not a
per-user credential system, and everyone holding the passphrase sees the
whole mailbox. It does not encrypt anything at rest. Treat it and the mail
passwords with the same care.

**A mailbox is a secret store.** Password resets, sign-in codes and magic
links all arrive by mail, so read access alone is enough to take over
accounts if it lands in the wrong hands or the wrong AI session. The
read-only design and the untrusted-content markers remove the write path and
the instruction channel; they do not make mail contents harmless. Connect
clients you trust. Agent workflows that need their own inboxes need their
own addresses, which is a different tool.

**A known gap.** `search`'s thread summaries include a display name for every
message in a matching thread, which the sender controls. A message in a
folder excluded by default (junk, trash) can still put its own
attacker-chosen name in front of you this way, even though its body never
does. `thread` and `show` are not subject to this. It is not fixed in this
release.

For a server that faces the internet,
[Running it on a server](server.md#hardening) lists the hardening steps in the
order of how much each buys you.
