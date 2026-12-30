# Install Your Mail MCP

You can follow these steps yourself, or give this page to an AI app that can
run commands on your computer.

You need:

- [Docker](https://docs.docker.com/get-started/get-docker/), installed and
  running.
- A mailbox with any provider that supports IMAP and login with a password.
- For Gmail, iCloud, Yahoo, Fastmail and some others, an app password, because
  they do not accept your normal password here: [create one for Gmail](https://myaccount.google.com/apppasswords)
  (turn on 2-step verification first), or
  [for iCloud](https://support.apple.com/en-us/102654). For another provider,
  search its help pages for "app password". Some providers, for example Zoho,
  also want you to turn on IMAP in the mailbox settings.
- A provider that accepts only OAuth2 over IMAP, such as Microsoft 365, does
  not work with these steps. It needs a token helper and a derived image; see
  [examples/oauth2](../examples/oauth2/README.md).

## If you are an AI agent

Follow the steps below for the user, with these rules:

- First run `docker ps -a --filter 'name=^your-mail-mcp$'`. If it lists a
  container, the server is already installed. Do not replace it. Go to
  step 5, or ask the user what they want.
- Ask which email accounts they have: the provider and the address of each.
- Never ask for a password in the chat. Create `.env` with empty values, give
  the user the full path, and wait until they say that they filled it in.
- After that, do not read `.env`, and do not run commands that print its
  values, such as `docker compose config` or `docker inspect`.
- Ask before you install Docker or anything else that is not on this page.
- At the end, run the [check without an app](#check-it-without-an-app). Tell the
  user how much mail is ready and which accounts failed to log in, if any. Then
  tell them to restart the app or open a new chat, because the new tools do not
  appear in the current one.

## 1. Download two files

```bash
mkdir your-mail && cd your-mail
curl -fsSLO https://raw.githubusercontent.com/wildsurfer/your-mail-mcp/main/compose.yaml
curl -fsSL https://raw.githubusercontent.com/wildsurfer/your-mail-mcp/main/accounts.example.json -o accounts.json
```

Keep this folder. The server needs it to start again after an update.

## 2. Add your accounts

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
full address. For another provider, search its help pages for "IMAP server" and
use that address as `host`. The server uses port 993 with encryption. If your
provider needs something else, add `port` and `tls` to the account, as described
in [the accounts file](reference.md#the-accounts-file).

## 3. Add your passwords

Leave `${WORK_PASS}` and `${PERSONAL_PASS}` in `accounts.json` as they are. The
real passwords go into a new file called `.env`, in the same folder:

```bash
WORK_PASS=your-gmail-app-password
PERSONAL_PASS=your-icloud-app-password
```

The name `.env` starts with a dot, so Finder and some other file managers hide
it. Keep this folder private, and do not put it in git or in a shared backup.
You can also [keep the passwords in a keychain or a Docker
secret](reference.md#the-accounts-file).

Write each password directly after the `=`, without spaces or quotes.

If you use another password name, for example `SHOP_PASS` for an account called
"shop", write it in three places. Without the third one, the login fails:

- `"password": "${SHOP_PASS}"` in `accounts.json`
- `SHOP_PASS=...` in `.env`
- `SHOP_PASS: ${SHOP_PASS:-}` under `environment:` in `compose.yaml`

## 4. Start it

```bash
docker compose up -d
docker compose logs --tail=50
```

A line like `sync: account work: recent: ok` means that the login worked. The
line `PUBLIC_URL unset: no HTTP listener, local sessions only` is normal until
you set up your phone.

You can search today's inbox after a few minutes. Older mail comes later. A
large Gmail account can take several days, because Google limits downloads to
about 2.5GB per day. In this case add `SYNC_TIMEOUT=8h` to `.env` and run
`docker compose up -d` again.

## 5. Connect your AI app

Claude Code:

```bash
claude mcp add --scope user your-mail -- docker exec -i your-mail-mcp your-mail-mcp stdio
```

Codex:

```bash
codex mcp add your-mail -- docker exec -i your-mail-mcp your-mail-mcp stdio
```

Cursor and VS Code, with one click:

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=your-mail&config=eyJjb21tYW5kIjoiZG9ja2VyIiwiYXJncyI6WyJleGVjIiwiLWkiLCJ5b3VyLW1haWwtbWNwIiwieW91ci1tYWlsLW1jcCIsInN0ZGlvIl19)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=your-mail&config=%7B%22command%22%3A%22docker%22%2C%22args%22%3A%5B%22exec%22%2C%22-i%22%2C%22your-mail-mcp%22%2C%22your-mail-mcp%22%2C%22stdio%22%5D%7D)

Claude Desktop and other apps take this in their MCP settings:

```json
{
  "mcpServers": {
    "your-mail": { "command": "docker", "args": ["exec", "-i", "your-mail-mcp", "your-mail-mcp", "stdio"] }
  }
}
```

Most apps need a restart or a new chat before they see the server. Then ask:
"What is the status of my mail?" The answer says how much mail is ready to
search, and shows an error for an account that could not log in.

### Check it without an app

This asks the server for its status directly:

```bash
(echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"check","version":"1"}}}'
echo '{"jsonrpc":"2.0","method":"notifications/initialized"}'
echo '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"status","arguments":{}}}'
sleep 5) | docker exec -i your-mail-mcp your-mail-mcp stdio
```

The answer shows the number of messages for each account. If it says
`messages indexed: 0` and `full mirror: complete`, the login worked and the
mailbox is empty.

## Next

- [Use it from your phone](phone.md)
- [Troubleshooting](reference.md#troubleshooting)
- [Notes for iCloud, Gmail and Dovecot](reference.md#provider-notes)

Claude Code can also take it as a plugin. It adds the server and a skill that
knows how to write good searches:

```
/plugin marketplace add wildsurfer/your-mail-mcp
/plugin install your-mail@your-mail-mcp
```
