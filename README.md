# Squad plugin for Claude

Connects Claude to your Squad recruiting workspace through Squad's MCP server (`https://app.gosquad.ai/api/mcp`). What you can do depends on the tools Squad exposes and your account's permissions. You need to sign in.

## What's inside

- `.mcp.json`: the Squad MCP server (streamable HTTP). OAuth runs automatically: Claude discovers Squad's authorization server, registers itself (dynamic client registration) and opens the browser to sign in. No client ID or secret is stored here.
- `skills/get-started`: connects and verifies the account and explains what's available. Run it as `/gosquad:get-started`, or ask "Connect my Squad account and show me what I can do."

## Install

**Claude Code:**

```
/plugin install gosquad --marketplace GO-SQUAD-AI/claude-plugin
```

On older versions, run `/plugin marketplace add GO-SQUAD-AI/claude-plugin` and then `/plugin install gosquad@gosquad`.

Then run `/mcp`, choose `plugin:gosquad:squad`, and choose **Authenticate**. A browser opens Squad's sign-in page.

**Claude desktop app / Cowork:** add the plugin, then connect Squad when asked (or under **Settings → Connectors**).

If you've already added Squad as a claude.ai connector, you don't need this plugin's server too. You'd just get the same tools twice.

Privacy: https://www.gosquad.ai/privacy
