# Your Mail MCP

Ask your AI app a question, and it finds the answer in all your email
accounts. It works with Claude, ChatGPT, Cursor, Codex and any other app that
supports MCP, on your laptop and on your phone.

[![Watch the video: how to connect AI to all your email accounts](docs/images/video.png)](https://youtu.be/m3B08fQrKBE)

You can ask things like:

- "I am at the door. What is the entry code for the apartment?"
- "What was the wifi password the hotel sent last summer?"
- "Is my washing machine still under warranty?"
- "Collect everything between me and the builder about the roof, and tell me
  who promised what."
- "What arrived this morning, in all my accounts, that needs an answer from
  me?"

It is free and open source. You run it on your own computer or server, so the
copy of your mail and your passwords stay there. It can read your mail, and it
cannot send, delete or move anything.

[Install it](#quick-start) · [Use it from your phone](#use-it-from-your-phone) · [Is it safe?](#security) · [Get help](#help)

## How it works

1. Your Mail MCP downloads a copy of your mail from Gmail, iCloud, Zoho, GMX
   or your own domain, and keeps it up to date.
2. It builds a search index over all accounts together.
3. When you ask a question, your AI app searches this index and opens the
   messages it needs.

MCP is the standard that AI apps use to connect to other tools. You add Your
Mail MCP to your app once, and after that you just ask.

For the technical details, with a diagram, read
[How it works](docs/how-it-works.md).

## Quick start

You need:

- A computer that can run [Docker](https://docs.docker.com/get-started/get-docker/).
- A mailbox that allows IMAP with a password. Gmail and iCloud do not accept
  your normal password here. Create an app password first:
  [for Gmail](https://myaccount.google.com/apppasswords) (turn on 2-step
  verification before that) or
  [for iCloud](https://support.apple.com/en-us/102654).

### 1. Download two files

```bash
mkdir your-mail && cd your-mail
curl -fsSLO https://raw.githubusercontent.com/wildsurfer/your-mail-mcp/main/compose.yaml
curl -fsSL https://raw.githubusercontent.com/wildsurfer/your-mail-mcp/main/accounts.example.json -o accounts.json
```

### 2. Add your accounts

Open `accounts.json` and put your accounts there. If you have only one, delete
the other.

```json
{
  "accounts": [
    { "name": "work", "host": "imap.gmail.com", "user": "you@example.com", "password": "${WORK_PASS}" },
    { "name": "personal", "host": "imap.mail.me.com", "user": "you", "password": "${PERSONAL_PASS}" }
  ]
}
```

For iCloud, `user` is only the part before `@icloud.com`. Login fails with the
full address. For another provider, search its help pages for "IMAP server"
and use that address as `host`.

### 3. Add your passwords

Leave `${WORK_PASS}` and `${PERSONAL_PASS}` in `accounts.json` as they are. The
real passwords go into a new file called `.env`, in the same folder:

```bash
WORK_PASS=your-gmail-app-password
PERSONAL_PASS=your-icloud-app-password
```

Keep this folder private, and do not put it in git or in a shared backup. You
can also [keep the passwords in a keychain or a Docker
secret](docs/reference.md#the-accounts-file).

For a third account, choose a new name, for example `SHOP_PASS`, and add it
under `environment:` in `compose.yaml` too.

### 4. Start it

```bash
docker compose up -d
docker compose logs -f     # shows the first download, Ctrl+C to leave
```

You can search today's inbox after a few minutes. Older mail comes later. A
large Gmail account can take several days, because Google limits downloads to
about 2.5GB per day. In this case add `SYNC_TIMEOUT=8h` to `.env`.

### 5. Connect your AI app

For Cursor and VS Code, click a button:

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=your-mail&config=eyJjb21tYW5kIjoiZG9ja2VyIiwiYXJncyI6WyJleGVjIiwiLWkiLCJ5b3VyLW1haWwtbWNwIiwieW91ci1tYWlsLW1jcCIsInN0ZGlvIl19)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=your-mail&config=%7B%22command%22%3A%22docker%22%2C%22args%22%3A%5B%22exec%22%2C%22-i%22%2C%22your-mail-mcp%22%2C%22your-mail-mcp%22%2C%22stdio%22%5D%7D)

For Claude Code, run:

```bash
claude mcp add your-mail -- docker exec -i your-mail-mcp your-mail-mcp stdio
```

<details>
<summary>Claude Desktop, Codex and other apps on this computer</summary>

Any client that starts an MCP server as a command:

```json
{ "command": "docker", "args": ["exec", "-i", "your-mail-mcp", "your-mail-mcp", "stdio"] }
```

Each session is a bridge into the running container, so every client sees
the same index and the same sync. Close the client and the session goes with
it.

Claude Code can also take it as a plugin, which adds the server and an
`email` skill that knows the query syntax:

```
/plugin marketplace add wildsurfer/your-mail-mcp
/plugin install your-mail@your-mail-mcp
```

Without a running stack,
`docker run -i --rm --env-file .env -v index:/index -v mail:/mail -v ./accounts.json:/config/accounts.json:ro ghcr.io/wildsurfer/your-mail-mcp`
starts a daemon for the life of one session. Fine for a look; use compose for
anything you want kept fresh.

</details>

Now ask your app: "What is the status of my mail?" It will tell you how much
mail is ready to search.

## Use it from your phone

The Claude and ChatGPT phone apps connect through the internet, so your server
needs a public HTTPS address. [Tailscale](https://tailscale.com/) can give you
one for free, and you do not need to open any port on your router. The
computer must be on when you ask. If you want it to work all the time,
[run it on a small server](docs/server.md).

### 1. Get an address

Install Tailscale on the same computer, then run:

```bash
tailscale funnel --bg 8080
```

It prints an address like `https://your-machine.your-tailnet.ts.net`. The
first time, it may ask you to allow Funnel for your account.

### 2. Choose a passphrase

Add two lines to `.env`:

```bash
PUBLIC_URL=https://your-machine.your-tailnet.ts.net
OAUTH_PASSPHRASE=a-long-phrase-that-you-can-type-on-a-phone
```

Make the passphrase long. It is the only thing between the internet and your
mail. Then restart:

```bash
docker compose up -d
```

### 3. Add it to your app

You do this once on the web, and then it appears on your phone. The address to
add is your `PUBLIC_URL` with `/mcp` at the end, for example
`https://your-machine.your-tailnet.ts.net/mcp`.

**Claude**

1. Open [claude.ai](https://claude.ai), go to **Settings → Connectors** and add
   a custom connector.
2. Enter a name and the address. Leave the advanced fields empty.
3. Enter your passphrase on the page that opens.
4. On your phone, turn the connector on from the tools menu in a chat.

**ChatGPT** (Pro, Plus, Business, Enterprise or Education)

1. Open ChatGPT on the web, go to **Settings → Security and login** and turn on
   **Developer mode**. In a company workspace, an admin may need to allow it.
2. Add a connector for a remote MCP server with the address, and choose OAuth.
3. Enter your passphrase on the page that opens.
4. On your phone, turn the connector on in a chat.

These menus change from time to time. If a name is different, look for the
place that adds a connector by URL. If the app refuses the address, check that
it is exactly the same as `PUBLIC_URL`, with `/mcp` at the end.

To close the public address, run `tailscale funnel --https=443 off`.

<details>
<summary>Cloudflare Tunnel instead of Tailscale, on your own domain</summary>

Use this for a hostname on a domain you own. `mail.example.com` below has to
be **your** domain, already added to your Cloudflare account; Cloudflare does
not hand out hostnames for named tunnels.

```bash
cloudflared tunnel login
cloudflared tunnel create your-mail
```

`create` prints the tunnel's UUID and the path of the credentials file it
wrote; `cloudflared tunnel list` prints the UUID again if you lose it. Route
the hostname, then write `~/.cloudflared/config.yml`:

```bash
cloudflared tunnel route dns your-mail mail.example.com
```

```yaml
tunnel: your-mail
credentials-file: /Users/you/.cloudflared/f9e2….json   # the path create printed
url: http://localhost:8080
```

```bash
cloudflared tunnel run your-mail
```

To keep it running: on Linux, `sudo cloudflared service install`. On macOS,
install it through Homebrew and use `brew services start cloudflared`,
because the `sudo` install path looks for its certificate under the root
user's home and will not find the one `cloudflared tunnel login` wrote to
yours.

Then set `PUBLIC_URL=https://mail.example.com` in `.env` and
`docker compose up -d`.

</details>

<details>
<summary>Claude Code or Codex from another computer</summary>

**Claude Code:**

```bash
claude mcp add --transport http your-mail https://your-host/mcp
```

**Codex:**

```bash
codex mcp add your-mail --url https://your-host/mcp
codex mcp login your-mail
```

</details>

## Security

Please read this before you connect a mailbox that you care about.

- **It only reads.** Nothing in the program can send, delete, move or tag a
  message in your account. If a malicious email tells your AI app to send
  something, this server has no tool for it.
- **Your AI app sees what it opens.** The copy of your mail stays with you, but
  the search results and messages used for an answer go to the AI app, and to
  the company behind it. With a local model, they stay on your machine.
- **Mail contains secrets.** Password resets and sign-in codes arrive by email.
  Connect only apps that you trust.
- **Your passwords are not encrypted on disk.** Protect the computer or server
  where you run it.
- **There was no outside security review.** I run it with one iCloud and two
  Gmail accounts. Other people run it too, and they have reported bugs and
  sent fixes.

The [security notes](docs/security.md) have all the details, with one known
gap. To report a security problem, see [SECURITY.md](SECURITY.md).

## The tools

Your AI app gets eleven read-only tools: it can search, open a message or a
whole conversation, get attachments and check for new mail. Junk and trash are
left out of search unless you ask for them. The full list and the query syntax
are in [The tools](docs/tools.md).

## Help

- [Troubleshooting](docs/reference.md#troubleshooting) and
  [notes for iCloud, Gmail and Dovecot](docs/reference.md#provider-notes)
- [All settings](docs/reference.md)
- [Run it on a server](docs/server.md)
- [Run it without Docker](docs/reference.md#without-docker)
- [Upgrade from 0.6.x](docs/upgrading.md)
- [Other email MCP servers](docs/how-it-works.md#other-email-mcp-servers), and
  when to choose one of them

If something does not work, please
[open an issue](https://github.com/wildsurfer/your-mail-mcp/issues).

[![MCP registry](https://img.shields.io/badge/MCP_registry-io.github.wildsurfer%2Fyour--mail--mcp-blue)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.wildsurfer)
[![Glama score](https://glama.ai/mcp/servers/wildsurfer/your-mail-mcp/badges/score.svg)](https://glama.ai/mcp/servers/wildsurfer/your-mail-mcp)
