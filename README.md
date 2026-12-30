# Respondo Agent Setup MCP

Connect a coding assistant to your [Respondo](https://respondo.ai) workspace to plan a support setup, prepare a draft AI agent, sync knowledge and check your chat widget. Respondo hosts the MCP server. You can connect directly without cloning this repository or installing a local server.

**Remote HTTP endpoint** `https://api.respondo.ai/mcp`

## 1. Create a workspace token

Open **Settings → Connected agents** in the intended workspace. Choose a short lifetime and start with `setup:read` for the connection check. Copy the token when it appears. Only grant additional permissions when you need them.

Keep the token out of prompts, configuration files and version control. For a terminal session, run these commands in Bash and paste the token at the hidden prompt.

```bash
read -r -s -p "Respondo agent token: " RESPONDO_AGENT_TOKEN
printf '\n'
export RESPONDO_AGENT_TOKEN
```

## 2. Configure your client

Use **one** of the following options. Merge the entry into any existing configuration. Start your client from the same terminal so it inherits the variable.

### Codex

Add this section to `~/.codex/config.toml`.

```toml
[mcp_servers.respondo]
url = "https://api.respondo.ai/mcp"
bearer_token_env_var = "RESPONDO_AGENT_TOKEN"
```

### Claude Code

Add this entry to `.mcp.json` in your project root. Keep the variable reference exactly as shown.

```json
{
  "mcpServers": {
    "respondo": {
      "type": "http",
      "url": "https://api.respondo.ai/mcp",
      "headers": {
        "Authorization": "Bearer ${RESPONDO_AGENT_TOKEN}"
      }
    }
  }
}
```

## 3. Check the connection

Try this prompt in your client.

> Call only `workspace_summary` on Respondo. Summarize the current settings and my role. Include the workspace name if available. Make no changes.

Check that the workspace is correct before continuing. If you get HTTP 401, check that the client inherited the environment variable and the token is still active. If a tool is missing, check the token scopes and your current workspace permissions. Never paste the token into chat for troubleshooting.

## 4. Set up a draft

Ask for a plan with `setup_plan`. Review it before allowing `setup_apply`. If you started with read-only access, create a new token with `setup:read` and `setup:write` for this step. Repeat the hidden prompt in step 1 with the new token, restart the client and repeat the connection check. Revoke the first token. Add other scopes only for the tasks you choose.

| Scope | Access |
| --- | --- |
| `setup:read` | Read workspace status, plan the setup and run checks |
| `setup:write` | Apply an approved plan and create handoffs |
| `knowledge:read` | Check knowledge sources and test draft answers |
| `knowledge:write` | Replace the synced repository documents |
| `widget:read` | Get installation guidance and verify the widget |

- **Knowledge sync** replaces the entire `repo` set. Send all documents you want to keep together, including unchanged files. Only share content approved for customer support.
- **Widget preview** — when calling `widget_install_guide`, set `language` to `"en"`. Use the temporary preview token only for private testing. Before committing or deploying the snippet, remove the entire `data-preview-token` attribute in HTML or the `dataset.previewToken` assignment in JavaScript. Check that the token value is gone.
- **Go live** requires a person to review and release the draft in Respondo. Connecting the assistant does not turn on the agent for visitors.

When finished, revoke access in **Settings → Connected agents**. Run `unset RESPONDO_AGENT_TOKEN` to clear the variable from your shell. Clearing the variable alone does not revoke the token.

## Documentation

- [Setup workflow and tool reference](https://respondo.ai/docs/agents)
- [Error codes and recovery](https://respondo.ai/docs/agents-errors)
- [Support MCP for signed-in end users](https://respondo.ai/docs/support-api-reference#op-post-support-mcp) uses a separate endpoint and authentication flow.
