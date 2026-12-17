# Use it from your phone

First [install it](install.md) and check that it works on your computer.

The Claude and ChatGPT phone apps connect through the internet, so your server
needs a public HTTPS address. [Tailscale](https://tailscale.com/) can give you
one for free, and you do not need to open any port on your router. The computer
must be on when you ask. If you want it to work all the time,
[run it on a server](server.md).

## If you are an AI agent

Follow steps 1 and 2 for the user, with these rules:

- Tell the user that step 1 puts the sign-in page of their mail server on the
  public internet, and wait for a clear yes.
- Never ask for the passphrase in the chat, and do not choose it. Add an empty
  `OAUTH_PASSPHRASE=` line to `.env`, give the user the full path, and wait
  until they say that they filled it in. Do not read `.env` after that.
- Do not start the server with `PUBLIC_URL` before the passphrase is there.
- Step 3 happens in the user's own browser. Give them the exact address and the
  steps for their app.

## 1. Get an address

[Install Tailscale](https://tailscale.com/download) on the computer where the
server runs, and sign in. Then run:

```bash
tailscale funnel --bg 8080
```

It prints an address like `https://your-machine.your-tailnet.ts.net`. The first
time, it may ask you to allow Funnel for your account.

## 2. Choose a passphrase

Add two lines to the `.env` file in your `your-mail` folder:

```bash
PUBLIC_URL=https://your-machine.your-tailnet.ts.net
OAUTH_PASSPHRASE=a-long-phrase-that-you-can-type-on-a-phone
```

Make the passphrase long. It is the only thing between the internet and your
mail. Then restart:

```bash
docker compose up -d
```

## 3. Add it to your app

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

These menus change from time to time. If a name is different, look for the place
that adds a connector by URL. If the app refuses the address, check that it is
exactly the same as `PUBLIC_URL`, with `/mcp` at the end.

## Turn it off

`tailscale funnel status` shows what is public. This closes the address:

```bash
tailscale funnel --https=443 off
```

## Claude Code or Codex on another computer

Claude Code:

```bash
claude mcp add --scope user --transport http your-mail https://your-host/mcp
```

Codex:

```bash
codex mcp add your-mail --url https://your-host/mcp
codex mcp login your-mail
```

## Cloudflare Tunnel instead of Tailscale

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
