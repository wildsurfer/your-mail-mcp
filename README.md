# Your Mail MCP

**The answer is somewhere in your email. Now your AI can find it.**

Your Mail MCP is a self-hosted, read-only MCP server that connects AI to all
your email accounts. It is free and open source. It runs on your own computer,
and you can ask from your laptop or your phone, in Claude, ChatGPT, Cursor,
Codex or any other app that supports MCP.

It works with any email provider that supports IMAP and login with a password or
an app password. This includes Gmail, iCloud, Yahoo, Fastmail, Zoho, GMX and
most mailboxes on your own domain.

[![Watch the video: how to connect AI to all your email accounts](docs/images/video.png)](https://youtu.be/m3B08fQrKBE)

## What you can ask

> **What is the door code for tonight?**
>
> The code is 4827. Your host sent it on Tuesday, to your iCloud address.

> **Is my washing machine still under warranty?**
>
> Yes, until March 2028. The receipt is attached to an email in your Gmail.

> **What did the builder promise about the roof?**
>
> To finish by 14 May, with the gutters included in the price. Both promises
> are in the email from 2 April.

These are examples. It searches all your accounts at once, so you do not need
to remember which address you used.

## Quick start

You need [Docker](https://docs.docker.com/get-started/get-docker/) and an AI
app that can run commands on your computer, such as Claude Code, Codex or
Cursor. Paste this into it:

```text
Install Your Mail MCP on this computer and connect it to this app.
Follow this guide: https://raw.githubusercontent.com/wildsurfer/your-mail-mcp/main/docs/install.md
```

It asks which email accounts you have and does the setup. You type the
passwords into a file on your computer, so they do not go into the chat.
Today's mail is ready in a few minutes. Older mail is downloaded in the
background, and you can already search what has arrived. A large Gmail account
can take several days, because Google limits downloads to about 2.5GB per day.

You can also [install it by hand](docs/install.md) in five steps.

## Use it from your phone

When it works on your computer, paste this:

```text
Make Your Mail MCP available on my phone.
Follow this guide: https://raw.githubusercontent.com/wildsurfer/your-mail-mcp/main/docs/phone.md
```

Your server gets its own web address, protected by a passphrase that you
choose. You add this address to Claude or ChatGPT once, and then you can ask
from your phone while your computer is on. If you want it to work all the
time, [run it on a small server](docs/server.md). You can also
[set up the phone by hand](docs/phone.md).

## How it works

Your Mail MCP keeps a copy of your mail on your computer and builds one search
index over all your accounts. Your AI app searches this copy, so it does not
connect to your email provider for every question. New mail is downloaded every
10 minutes. The [technical description](docs/how-it-works.md) has a diagram.

## Security

- The copy of your mail and your passwords stay on your own computer or
  server.
- It can read your mail, and it cannot send, delete or move anything.
- The company behind your AI app sees the search results and the messages used
  for an answer. If you use a local model, they stay with you too.

No independent security expert has checked the code yet. It is open source, so
you or your AI can read it. The [security notes](docs/security.md) say what is
protected and what is not.

## Questions?

Give this repository to your AI and ask, or read [the docs](https://github.com/wildsurfer/your-mail-mcp/tree/main/docs).
If something does not work, [open an issue](https://github.com/wildsurfer/your-mail-mcp/issues).

[![MCP registry](https://img.shields.io/badge/MCP_registry-io.github.wildsurfer%2Fyour--mail--mcp-blue)](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.wildsurfer)
[![Glama score](https://glama.ai/mcp/servers/wildsurfer/your-mail-mcp/badges/score.svg)](https://glama.ai/mcp/servers/wildsurfer/your-mail-mcp)
