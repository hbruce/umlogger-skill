# Connect to Umlogger

Server: `https://data.umlogger.com/mcp` (remote, Streamable HTTP)

Signing in is usually easiest, because there's no token to copy. Access is read-only unless the user chooses **Read and write**. Apps that sign in **never see ingest keys or ingest URLs**.

Before changing a config file, look for an existing Umlogger server. Keep other servers and settings, and don't print any tokens you find. The user has to approve the connection themselves in their browser. They should only approve one they just started, and check the app, return address, and account first.

## Claude Code

```bash
claude mcp add --transport http umlogger https://data.umlogger.com/mcp
```

This adds it for the user in the current project. For all their projects, put `--scope user` before `umlogger`. In Claude Code, the user then runs `/mcp`, chooses **umlogger**, and signs in.

## OpenCode 2

Merge this into `~/.config/opencode/opencode.json`, or into `opencode.json` for one project:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "umlogger": {
        "type": "remote",
        "url": "https://data.umlogger.com/mcp"
      }
    }
  }
}
```

To sign in, don't set `"oauth": false`. **Restarting OpenCode's background server interrupts active work, including yours if you're running in OpenCode.** Ask the user to finish any active work, then run these commands themselves:

```bash
opencode service restart
opencode mcp auth umlogger
```

If OpenCode can't find the server, wait a moment and run the second command again. `opencode mcp list` shows whether it's connected.

## Cursor

Merge this into `~/.cursor/mcp.json`, or into `.cursor/mcp.json` for one project:

```json
{
  "mcpServers": {
    "umlogger": {
      "url": "https://data.umlogger.com/mcp"
    }
  }
}
```

The user signs in from Cursor's MCP settings. With Cursor's command-line tool, they run `cursor-agent mcp login umlogger`.

## Other apps

For Claude on the web, ChatGPT, or an access token, use the [current setup guide](https://umlogger.com/docs/mcp). Tokens are useful for scripts, and for AI tools that need to find ingest URLs. Finding them needs a **read & write** token and a metric the user owns. Only suggest this if it's needed, because it gives the AI more access. The user creates the token under **Settings → Access tokens (MCP)** and stores it outside the chat. Never commit it.

## Check the connection

Call `list_metrics`. A successful but empty result means the connection works, but there are no metrics the user can access. Don't create a test metric unless they ask.

| Problem | What to do |
|---|---|
| Asked to sign in, or `401` | Sign in again. With a token, check that it's an `ump_` token that still works, without displaying it. Don't use a `pk_`, `pmk_`, or `sk_` key. |
| No write tools | If the user wants to make changes, disconnect the app under **Settings → Connected apps**. Then connect again with **Read and write**, or use a read & write token. |
| `ingestUrl` is `null` | The app signed in, the token is read-only, the user doesn't own the metric, or it has no ingest key. For their own metric, they can copy its key from the console to their secret store. They don't need to give the AI more access. |
| Metric is missing | Check the name. If someone else owns it, ask them to share it. |
| `429` | Wait a minute, then make fewer requests. |
| Unexpected error with a reference ID | Give the user the ID. If it happened while making a change, check whether it worked before trying again. |
