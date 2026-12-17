# GoSquad for Claude

Connects Claude to your Squad recruiting workspace through Squad's MCP server (`https://app.gosquad.ai/api/mcp`). What you can do depends on the tools Squad exposes and your account's permissions. You need to sign in.

## What the Squad tools can do

- **Read:** open roles and their details, your candidates and their applications, your pipeline, messages from client hiring teams, your updates and your earnings.
- **Change:** add candidates from résumés as drafts for you to review, and, after you confirm a preview, edit your own candidates and submit them to roles.
- **Send:** a question about a role to the client's hiring team, and an invite email to a candidate when you invite them to a role.
- **Delete:** candidate drafts you added but haven't submitted.

Squad staff accounts also get admin tools that can create, edit, publish, pause or close roles, send role updates to recruiters, cancel scheduled updates, remove a role's source files, edit recruiter notes, and add or remove a recruiter's access to a role.

Claude sends, changes or deletes something only when you ask, and most of these actions show you a preview to confirm first.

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

**claude.ai, Claude desktop app or Cowork:** add Squad as a custom connector under **Settings → Connectors → Add custom connector**, with the URL `https://app.gosquad.ai/api/mcp`, then choose **Connect** and sign in to Squad.

If you've already added Squad as a claude.ai connector, you don't need this plugin's server too. You'd just get the same tools twice.

Privacy: https://www.gosquad.ai/privacy
