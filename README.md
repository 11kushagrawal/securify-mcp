# Securify for AI apps

Ask your AI app to check its own MCP setup. Securify gives it a security score, what to fix first, and known problems in the packages your servers run.

Free, with no account. The address is `https://secfy.intechygence.workers.dev/mcp`.

## Add it with a button

[![Add to Claude](https://img.shields.io/badge/Add%20to%20Claude-0a756c?style=for-the-badge)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Securify&connectorUrl=https%3A%2F%2Fsecfy.intechygence.workers.dev%2Fmcp) [![Add to Cursor](https://img.shields.io/badge/Add%20to%20Cursor-0a756c?style=for-the-badge)](https://secfy.intechygence.workers.dev/add/cursor) [![Add to VS Code](https://img.shields.io/badge/Add%20to%20VS%20Code-0a756c?style=for-the-badge)](https://secfy.intechygence.workers.dev/add/vscode) [![Add to Codex](https://img.shields.io/badge/Add%20to%20Codex-0a756c?style=for-the-badge)](https://secfy.intechygence.workers.dev/add/codex)

No terminal needed. Each button opens the app, and you confirm there. If nothing opens, that app is not installed on this computer.

- **Claude** covers the website, the desktop app, and Claude Code when you sign in with the same account. Press Add, and choose No sign-in if it asks. The free plan allows one custom connector. On Team and Enterprise plans, an owner adds it.
- **Cursor** is now called Grok Build. The same button works for it.
- **VS Code** adds Securify for GitHub Copilot. Press Install.
- **Codex** opens the Codex app with a message ready. Press send, and approve the change when it asks.

## Add it in a terminal

Use these only for the terminal versions. If it says "command not found", that tool is not installed on this computer.

**Claude Code**

```bash
claude mcp add -s user --transport http securify https://secfy.intechygence.workers.dev/mcp
```

**Codex**

```bash
codex mcp add securify --url https://secfy.intechygence.workers.dev/mcp
```

**Copilot CLI**

```bash
copilot mcp add --transport http securify https://secfy.intechygence.workers.dev/mcp
```

**Gemini CLI**

```bash
gemini mcp add -s user -t http securify https://secfy.intechygence.workers.dev/mcp
```

**Qwen Code**

```bash
qwen mcp add -t http securify https://secfy.intechygence.workers.dev/mcp
```

## Add it to ChatGPT

1. On the web, open [Plugins](https://chatgpt.com/plugins), press the plus button, then **Add custom MCP server**.
2. Name it Securify and paste `https://secfy.intechygence.workers.dev/mcp` as the server URL.
3. For authentication, choose **No authentication**. Accept the warning, then press **Create as a plugin**.
4. Install the plugin, then choose it in a new chat.

If you do not see the option, your plan or workspace may not allow custom servers.

## Add it to DeepSeek

These steps are for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness), DeepSeek's own agent app. Add this to the end of `~/.dsh/cordis.patch.yml`, or create the file if it is not there:

```yaml
- insert:
    - id: securify
      name: '@deepseek-ai/dsh-mcp-client'
      config:
        serverName: securify
        transport: streamable-http
        url: https://secfy.intechygence.workers.dev/mcp
```

Then restart DeepSeek Harness. It is a preview, so this step may change.

This does not work in the DeepSeek chat website. If you use a DeepSeek model inside Claude Code or Codex, follow the steps for that app.

## If your app asks for a command

First look for a type setting. Choose HTTP, Streamable HTTP, or Remote, and paste the address. No command is needed then.

If the app accepts only a command, use these. You need [Node.js](https://nodejs.org) installed.

- **Command:** `npx`
- **Arguments:** `-y mcp-remote@0.21.4 https://secfy.intechygence.workers.dev/mcp`

Or paste this into the app's config file:

```json
{
  "mcpServers": {
    "securify": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote@0.21.4",
        "https://secfy.intechygence.workers.dev/mcp"
      ]
    }
  }
}
```

This runs [mcp-remote](https://www.npmjs.com/package/mcp-remote), an open-source tool made by others, which passes requests from your app to Securify.

## What to ask

- "Use Securify to check my MCP config."
- "Use Securify to check the packages my MCP servers run."

## What is sent

Your AI app reads the config and sends Securify only server names, which problems it found, and package names and versions. Securify has no input for config text, commands, or secret values, and saves nothing. Your AI app's own provider sees whatever the app reads.

Your AI app can miss things. For an exact check, use [Paste scan](https://secfy.intechygence.workers.dev/scan.html), which runs in your browser.

[Securify](https://secfy.intechygence.workers.dev) · [Docs](https://secfy.intechygence.workers.dev/docs.html#connect) · [Security](https://secfy.intechygence.workers.dev/security.html) · [Privacy](https://secfy.intechygence.workers.dev/privacy.html)
