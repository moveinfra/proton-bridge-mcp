# proton-bridge-mcp

An MCP server that lets Claude, Cursor or any other MCP client work with your Proton Mail and Proton Calendar.

Proton has no public mail or calendar API. This server uses the two doors Proton does offer:

- **Mail** through [Proton Mail Bridge](https://proton.me/mail/bridge), the desktop app that exposes your mailbox as IMAP and SMTP on `127.0.0.1`. Bridge needs a paid Proton plan. Your mail stays end-to-end encrypted on Proton's side; Bridge decrypts it locally.
- **Calendar** through calendar share links (ICS). That is read-only, so new meetings go out as email invitations that people accept into their own calendar.

Not affiliated with or endorsed by Proton AG. Built by [MoveInfra](https://moveinfra.eu) because we run our own mail on Proton and wanted our agents to read it.

## Tools

| Tool | What it does |
|---|---|
| `mail_folders` | Folders and labels with message and unread counts |
| `mail_search` | Search one folder by sender, recipient, subject, text, date range, unread |
| `mail_read` | One message: headers, plain-text body, attachment names. Leaves it unread unless asked |
| `mail_update` | Mark read or unread, star, move to a folder. Refuses Trash and Spam and never deletes |
| `mail_draft` | Save a message to Drafts. Nothing is sent |
| `mail_send` | Send a message now |
| `calendar_events` | Events in a date range, recurring events expanded |
| `calendar_invite` | Email an iCalendar invitation (METHOD:REQUEST) |

Replies keep the thread when you pass `inReplyTo` with the Message-ID that `mail_read` returns.

There is no delete tool on purpose. Prefer `mail_draft` and let a person press Send; keep `mail_send` behind your client's approval prompt.

## Install

Node 20 or newer.

```sh
git clone https://github.com/moveinfra/proton-bridge-mcp
cd proton-bridge-mcp && npm install
```

### 1. Bridge

Install Bridge, sign in, and open your account in it. Under "Mailbox details" you see the username (usually your address) and a **Bridge password**. Bridge generates that password; it is not your Proton password and only works against Bridge on your own machine.

### 2. Config

`~/.config/proton-mcp/config.json` (or point `PROTON_MCP_CONFIG` at another file):

```json
{
  "username": "you@example.com",
  "from": "you@example.com",
  "host": "127.0.0.1",
  "imapPort": 1143,
  "smtpPort": 1025,
  "smtpSecurity": "SSL",
  "calendars": [
    { "name": "Main", "keychainAccount": "main" }
  ]
}
```

Ports and the SMTP security mode (`SSL` or `STARTTLS`) must match what Bridge shows. Recent Bridge versions use SSL for SMTP.

### 3. Password

On macOS the password goes in the Keychain. Run this in a Terminal window; it prompts, and nothing is echoed or written to a file:

```sh
security add-generic-password -U -s proton-mcp-bridge -a you@example.com -w
```

On Linux or Windows, set `PROTON_BRIDGE_PASSWORD` in the MCP client's environment instead. `PROTON_BRIDGE_USERNAME` overrides `username` from the config.

Bridge uses a self-signed certificate. The server skips certificate checks only when the host is `127.0.0.1` or `localhost`.

### 4. Calendar

In Proton Calendar on the web: Settings → Calendars → pick a calendar → Share → "Share with anyone" → Full view → copy the link. Anyone with that link can read the calendar, so treat it like a password.

macOS:

```sh
security add-generic-password -U -s proton-mcp-calendar -a main -w
```

Elsewhere, add `"urlEnv": "PROTON_CAL_MAIN"` to the calendar entry and put the link in that environment variable. Add one entry per calendar.

### 5. Add it to your client

Claude Code:

```sh
claude mcp add -s user proton -- node /path/to/proton-bridge-mcp/server.mjs
```

Claude Desktop, Cursor and others take the same command in their MCP config:

```json
{
  "mcpServers": {
    "proton": { "command": "node", "args": ["/path/to/proton-bridge-mcp/server.mjs"] }
  }
}
```

Bridge has to be running whenever the client uses the mail tools.

## Limits

- You can't create events in your own Proton Calendar: Proton has no write API for it. `calendar_invite` sends an invitation instead.
- Share links show events as Proton publishes them, with a short delay after changes.
- Search runs on Bridge's local copy. Right after you add an account, Bridge syncs for a while and results are incomplete until it finishes.
- Attachments are listed, not downloaded.

## License

Apache-2.0
