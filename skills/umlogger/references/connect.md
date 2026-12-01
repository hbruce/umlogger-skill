# Connect to Umlogger

Server: `https://data.umlogger.com/mcp` (remote, Streamable HTTP)

Signing in is usually easiest, because there's no token to copy. The user chooses the access when they approve the connection. Tell them what the task needs before they sign in:

- **Read only** (the default): find and analyze metrics.
- **Read and write:** also create metrics, log data, and add notes.

For code that logs data, the user can also tick **Let this app get ingest keys for metrics you own**. It only appears after they choose **Read and write**, and it's off by default. It adds the `get_ingest_key` tool. Before they choose, explain that:

- you can then save the key without them having to copy it
- you and the AI provider may see the key, and it may appear in the app's tool history
- anyone with the key can log data to that metric, but can't read its data
- the key keeps working after they disconnect the app. To stop it, they disconnect the app first, then choose **Replace key** on the metric's page. While the app is connected, it can also get the new key

Only suggest this if their code needs a key that isn't already in its secrets. If they'd rather not allow it, they can copy the key from the console to their secret store.

Offer to make the setup changes for the app you're running in. If the user agrees, make them instead of only listing the steps. If you can't change its settings, give the user the exact steps. If you don't know which app it is, ask.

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

For Claude on the web, ChatGPT, or an access token, use the [current setup guide](https://umlogger.com/docs/mcp). Tokens are useful for scripts, and for apps that can't sign in. A **read & write** token can get the keys and URLs of every metric the user owns, so only suggest one if it's needed. The user creates the token under **Settings → Access tokens (MCP)** and stores it outside the chat. Never commit it.

## Check the connection

Call `list_metrics`. A successful but empty result means the connection works, but there are no metrics the user can access. Don't create a test metric unless they ask.

If the task needs changes, also check that the write tools are there. Then **go back to what the user originally asked for**. If the tools don't appear, the user may need to restart the app or start a new session. Before they do, give them a short prompt that includes the original task, such as: "Umlogger is connected. Create the Signups metric and add the tracking."

| Problem | What to do |
|---|---|
| Asked to sign in, or `401` | Sign in again. With a token, check that it's an `ump_` token that still works, without displaying it. Don't use a `pk_`, `pmk_`, or `sk_` key. |
| No write tools | If the task needs changes, offer to help the user reconnect. They disconnect the app under **Settings → Connected apps**, then sign in again and choose **Read and write**. If they use a token, they need a read & write one. |
| `ingestUrl` is `null` | This is normal for apps that sign in. If their code needs the key, use `get_ingest_key`. |
| `get_ingest_key` is missing | Ingest keys aren't allowed for this connection. If the task needs a key, explain the risks above and offer to help the user reconnect. They disconnect the app under **Settings → Connected apps**, then sign in again, choose **Read and write**, and tick the ingest key option. If they'd rather not, they can copy the key from the console to their secret store. |
| `get_ingest_key` is refused | Only the metric's owner can get its key. Ask the owner to add it to the project's secrets, or ask the user whether to create a separate metric. |
| Metric is missing | Check the name. If someone else owns it, ask them to share it. |
| `429` | Wait a minute, then make fewer requests. |
| Unexpected error with a reference ID | Give the user the ID. If it happened while making a change, check whether it worked before trying again. |
