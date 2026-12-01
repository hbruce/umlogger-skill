# Add Umlogger tracking to code

## Contents
- [Plan it](#plan-it)
- [Save the key](#save-the-key)
- [Request format](#request-format)
- [JavaScript or TypeScript](#javascript-or-typescript)
- [Python](#python)
- [Shell and cron jobs](#shell-and-cron-jobs)
- [Check it](#check-it)

## Plan it

1. **Look at the project first.** Reuse its Umlogger helper, HTTP client, settings, and background jobs if it has them.
2. **Agree on the metric, then find or create it through MCP.** Use `count` with a value of `1` for each event, or `value` for a measurement. Keep units consistent. Check `list_metrics`, and if the metric doesn't exist, call `create_metric`. **If you need to do this but MCP isn't connected, offer to connect it before sending the user to the console.** See "If MCP isn't connected" in the main skill. Adding code doesn't create the metric. If the user says the metric already exists and gives you the name of the environment variable for its key, you don't need MCP. An environment variable name alone doesn't mean the metric exists.
3. **Find where the event succeeds.** For example, record an order after its database transaction is saved, not when someone clicks a button. Job queues and webhooks can run more than once, so use the project's existing duplicate check if it has one. Otherwise, tell the user about the risk.
4. **Keep the key on the server.** Use one environment variable or secret for each metric, such as `UMLOGGER_SIGNUPS_KEY`. Follow [Save the key](#save-the-key). The key is part of the request URL, so don't log that URL, or errors that include it. Also check whether tracing or error reporting records outgoing URLs.
5. **Don't let tracking break the app.** Set a short timeout and handle errors, including non-200 responses. If the key isn't set, skip tracking. If every event matters, use a reliable queue and prevent duplicates.

**Don't retry automatically after a timeout.** The first request may have worked, and Umlogger doesn't remove duplicates. Setting the same timestamp doesn't prevent them either.

**Browser code:** everyone can see a key in browser code and use it to send false data, even if it's a `pmk_` key. Use the server whenever you can. If it has to be in the browser, only use that metric's `pmk_` key, explain the risk, and get the user's approval. Never put `pk_`, `sk_`, or `ump_` in browser code. Don't use browser data for billing or other important decisions.

## Save the key

The code reads the key from an environment variable, so the key must never be in the code itself. If the key is already in the project's secrets, use that. Otherwise:

1. **Choose where to save it before you get it.** Use the project's existing secret store. For local development, this is often `.env` or `.env.local`. For a local file, run `git check-ignore -q <file>` to check that Git ignores it, and `git ls-files -- <file>` to check that it isn't already tracked. Git can still track an ignored file. If the file isn't ignored, add it to `.gitignore` first. If it's already tracked, **don't save the key there**. Choose another file or ask the user. If the project doesn't use Git, make sure the file won't be published, deployed, or included in browser code.
2. **Call `get_ingest_key` once for each metric.** If the tool is missing, explain the risks in [connect.md](connect.md) and offer to help the user reconnect with ingest keys allowed. If they'd rather not, ask them to copy the key from the metric's `consoleUrl` to their secret store. They shouldn't paste it into the chat.
3. **Save the key without showing it.** If you can, use a file-editing tool instead of putting the key in a shell command, because commands may be saved in the shell history or logs. Keep the file's other values and don't print the file or a diff that includes the key. If that variable already has a different value, ask before replacing it. The app's tool history may still include the key, so don't say that nobody else can see it.
4. **Add only an empty value to `.env.example`**, if the project has one. Check which files Git will commit, without printing the key. Make sure the key isn't in any of them.
5. **Make sure the app loads the variable.** Check how it loads its settings. A `.env` file doesn't work by itself in every project or cron job.
6. **Set up each place the app runs.** A key saved locally won't reach production. Ask before changing production or shared secrets. If you have access, use the provider's secret store and send the key through a prompt or standard input, not in the command. Otherwise, tell the user which variable to add and where. Don't deploy or restart the app unless they ask.

### If a key leaks

Anyone in the organization can replace a metric's key under **Settings → Metric keys**, even if the metric is private or its owner has left. Anyone who can open the metric can also do it on the metric's page. You can't do this through MCP. If it's someone else's metric, suggest checking with them first. If they're still in the organization, Umlogger tries to email them that the key was replaced, without including the key. Someone who can't open the metric needs to save the new key before closing the dialog, because they won't see it again. Only the owner can get it with `get_ingest_key`. Explain that the old key stops working immediately, so data sent with it isn't saved until everything uses the new key. Let the user choose when to do it. If they don't trust a connected app or an access token that could get the key, they need to disconnect or revoke it **before** replacing the key. If someone the metric is shared with may have leaked it, they need to stop sharing it with that person first. Then follow the steps above to update the key everywhere it's used. If the variable already has the old key and the user has confirmed they replaced it, you don't need to ask again before updating it locally. Still ask before changing production or shared secrets. Don't remove a leaked key from Git history unless the user asks. Replacing it is what stops it from working.

## Request format

`GET https://data.umlogger.com/api/m`

| Parameter | Value |
|---|---|
| `key` | The metric's ingest key, usually starting with `pmk_` |
| `value` | A finite number. Zero and negative numbers work |
| `timestamp` | Optional. Include seconds and a time zone, such as `2026-11-30T09:00:00Z` |

Let your HTTP library encode the parameters. In a URL, an unencoded `+` in `+01:00` becomes a space, and the request fails. If you leave out the timestamp, Umlogger uses the time it receives the data. If sending may be delayed, such as from a queue, send the time the event happened.

| Response | Meaning |
|---|---|
| `200 {"ok":true}` | Saved. It may also include a `warning` |
| `400` | The value or timestamp is missing or invalid |
| `401` | The key is missing or invalid |
| `429` | Too many requests. The limit is 120 a minute for each key |

For high-volume events, add them up in your app and send the total for each period to a `count` metric. Averages can't be combined this way without changing their meaning, so check with the user before combining `value` samples.

## JavaScript or TypeScript

Use this on the server (Node 18 or later). For TypeScript, add types such as `key: string | undefined` and `value: number`.

```js
export async function trackMetric(key, value) {
  if (!key) return
  try {
    const url = new URL('https://data.umlogger.com/api/m')
    url.searchParams.set('key', key)
    url.searchParams.set('value', String(value))
    const response = await fetch(url, { signal: AbortSignal.timeout(2000) })
    if (!response.ok) console.warn(`Umlogger tracking failed: ${response.status}`)
    await response.body?.cancel()
  } catch {
    // Don't log the error: it could include the URL and its key.
    console.warn('Umlogger tracking failed')
  }
}
```

After the event succeeds:

```js
await trackMetric(process.env.UMLOGGER_SIGNUPS_KEY, 1)
```

This can add up to two seconds. To avoid the wait, use the project's background jobs or its platform's supported way to finish work after responding. Serverless platforms may stop work you don't wait for, so don't just remove `await`.

## Python

This only uses Python's standard library. If the project already has an HTTP client, use that with the same timeout and error handling. This code blocks, so don't call it directly from async code.

```python
from urllib.parse import urlencode
from urllib.request import urlopen


def track_metric(key, value):
    if not key:
        return
    query = urlencode({"key": key, "value": value})
    try:
        with urlopen(f"https://data.umlogger.com/api/m?{query}", timeout=2):
            pass
    except Exception:
        # Don't log the error: it could include the URL and its key.
        print("Umlogger tracking failed")
```

## Shell and cron jobs

This records a successful run and keeps the job's exit code if it fails. Replace `./backup.sh` with the real command. `-K -` keeps the key out of the process list:

```bash
#!/usr/bin/env bash

./backup.sh
status=$?

if [ "$status" -eq 0 ] && [ -n "${UMLOGGER_BACKUP_KEY:-}" ]; then
  printf 'url = "https://data.umlogger.com/api/m"\nget\ndata-urlencode = "key=%s"\ndata-urlencode = "value=1"\n' "$UMLOGGER_BACKUP_KEY" |
    curl -fsS --max-time 2 -o /dev/null -K - 2>/dev/null || echo "Umlogger tracking failed" >&2
fi

exit "$status"
```

Cron often doesn't load the user's shell settings, so use the server's existing way to store secrets. This doesn't report missed runs by itself. To get an email when data stops arriving, the user can add an alert in the console.

## Check it

1. Run the project's tests. Use a fake HTTP server or client, not the real metric. Check that a success sends the right value once, and that failed events send nothing. Also check that the app still works with a missing key, an error response, or a timeout.
2. Search the changes for real keys before committing.
3. **Only send a real sample if the user agrees.** It changes their data and may trigger an alert. Use a real event or a separate test metric, send it once, then check it with `get_recent_samples` or in the console. A `200` confirms it was saved, but not that the key belongs to the right metric.
4. Tell the user whether the metric exists, where its key is saved (but not the key itself), which places still need it, where events are recorded, and what you haven't tested.
