# Umlogger skill

An [Agent Skill](https://agentskills.io) that helps AI coding tools work with [Umlogger](https://umlogger.com), a simple service for tracking custom metrics. It uses the same standard `SKILL.md` for OpenCode, Claude Code, and other tools that support Agent Skills.

## What it helps with

- **Analyze:** compare time periods, look into spikes, and spot missing data.
- **Annotate:** mark deploys, launches, and incidents.
- **Track:** add signups, orders, latency, errors, or cron jobs to your code, without exposing keys or breaking your app.
- **Log data:** create metrics and add past data without duplicates.
- **Connect:** set up the [Umlogger MCP server](https://umlogger.com/docs/mcp).

The skill tells your AI tool how to use Umlogger. The MCP server gives it access to your metrics. They're installed separately, and **installing the skill doesn't give it any access to your account**. If the MCP server isn't connected, the skill tells your AI tool to offer to help you connect it. With **Read and write** access, it can then create metrics for you. If you also allow ingest keys, it can save a metric's key locally and add code that logs data, so you don't need to copy the key. Keys keep working after you disconnect the app, until you replace them, so [read about the risks](https://umlogger.com/docs/mcp#security) first. You don't need the MCP server if the metric exists and its key is already in your app's secrets.

## Install

Read the [skill](skills/umlogger/SKILL.md) before you install it. It only contains Markdown instructions, with no scripts that run when you install it. Its guides include example commands and code.

### OpenCode

To install it for all your projects:

```bash
npx skills add hbruce/umlogger-skill --skill umlogger --global --agent opencode
```

### Claude Code

```bash
npx skills add hbruce/umlogger-skill --skill umlogger --global --agent claude-code
```

For both, use `--agent opencode claude-code`. To install it only in the current project, leave out `--global`. For other tools, leave out `--agent` and follow the prompts.

`npx skills` is a [separate open-source installer](https://github.com/vercel-labs/skills) that needs Node.js 22.20 or later. It collects anonymous usage data. To turn that off, put `DISABLE_TELEMETRY=1` before the command.

### Without the installer

Copy `skills/umlogger`, including its `references` folder, to one of these:

| Tool | All projects | One project |
|---|---|---|
| OpenCode | `~/.config/opencode/skills/umlogger` | `.opencode/skills/umlogger` |
| Claude Code | `~/.claude/skills/umlogger` | `.claude/skills/umlogger` |

OpenCode also finds skills in `~/.claude/skills` and `~/.agents/skills`, so you don't need a second copy there. If the skill doesn't appear, start a new session.

## Connect your metrics

To let your AI tool read your metrics, follow the [MCP setup guide](https://umlogger.com/docs/mcp). Signing in gives it read-only access unless you choose otherwise. Never paste a key or token into a chat.

## Try it

Your AI tool can use the skill when you mention Umlogger. In Claude Code, you can also start a message with `/umlogger`.

- "Use Umlogger to compare signups for the last 30 days with the 30 days before."
- "Why did API latency spike in Umlogger yesterday? Check for deploys."
- "Create an Umlogger metric for completed orders, and add tracking to my code."
- "Add 'Deployed v2.3' to my error rate in Umlogger. The deploy finished at 14:05 UTC."

AI can make mistakes, so review its changes before you approve them.

## Help

Found a problem with the skill? [Open an issue](https://github.com/hbruce/umlogger-skill/issues), but don't include keys, tokens, or private data. For help with your Umlogger account, [contact us](https://umlogger.com/contact).

## License

[MIT](LICENSE)
