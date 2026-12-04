# Chattermill plugin for AI agents

This plugin connects your AI agent to your Chattermill workspace. One install gives the agent two things:

- **The Chattermill MCP server** at `https://app.chattermill.com/mcp`. It has tools for feedback, themes, observations, metrics, NPS drivers and dashboards. You sign in with your Chattermill account, and the agent sees only the projects your account can see.
- **The `chattermill-best-practices` skill.** It shows the agent how to find theme and segment IDs before filtering, how to build filters the tools accept, and how to link back to the same view in the Chattermill app.

The same repo installs in Claude Code, Claude desktop and Cowork, ChatGPT, Cursor, Codex, GitHub Copilot CLI and Gemini CLI. Install it once per agent. If you also add the MCP server to that agent by hand, remove the manual entry, or you'll end up with two copies and two sign-ins.

## Install

Chattermill is listed in two plugin directories:

- **Claude:** [Chattermill in the Claude plugin directory](https://claude.ai/customize/plugins/id/f8c427b4-415b-4512-b052-bb75db8443b8%40anthropic-plugin-directory?via=directory), for Claude Code, Cowork and the Claude apps.
- **ChatGPT:** [Chattermill in ChatGPT plugins](https://chatgpt.com/plugins/plugin_asdk_app_69b68494bb7c8191b63833394c527d52).

Open the link and click Install. For other agents, or to install from this repo, follow the steps below.

### Claude Code

```
/plugin marketplace add chattermill/agent-plugins
/plugin install chattermill@chattermill
```

Then run `/mcp`, pick `plugin:chattermill:chattermill` and sign in.

### Claude desktop and Cowork

Install Chattermill from the [Claude plugin directory](https://claude.ai/customize/plugins/id/f8c427b4-415b-4512-b052-bb75db8443b8%40anthropic-plugin-directory?via=directory). You can also add `chattermill/agent-plugins` as a plugin marketplace in settings, then install `chattermill`.

### ChatGPT

Install Chattermill from [ChatGPT plugins](https://chatgpt.com/plugins/plugin_asdk_app_69b68494bb7c8191b63833394c527d52), then sign in with your Chattermill account when ChatGPT asks.

### Cursor

Open Settings, go to Plugins, search for Chattermill and click Install.

### Codex

```bash
codex plugin marketplace add chattermill/agent-plugins
codex plugin add chattermill@chattermill
```

### GitHub Copilot CLI

```bash
copilot plugin marketplace add chattermill/agent-plugins
copilot plugin install chattermill@chattermill
```

### Gemini CLI

```bash
gemini extensions install https://github.com/chattermill/agent-plugins
```

### Any other agent

For the skill alone, in any agent that reads Agent Skills:

```bash
npx skills add chattermill/agent-plugins
```

Then add the MCP server through your client's own MCP settings, using the URL `https://app.chattermill.com/mcp` and HTTP transport. The server handles sign-in with OAuth.

## US workspaces

If your workspace is on the US instance, the server URL is `https://app-us.chattermill.com/mcp`.

The plugin connects to the EU/global URL. Add the US URL as a manual MCP server in your agent's settings instead of installing the plugin's server, and install the skill on its own with `npx skills add chattermill/agent-plugins`.

## Example prompts

- "What's dragging our NPS down this quarter?"
- "Show me comments about delivery delays from Germany last month."
- "Compare negative sentiment about onboarding in Q2 and Q3, and link me to the chart."

## How the repo is laid out

The skill lives once in `skills/`, and every agent reads it from there. Each agent has its own small manifest pointing at the same content:

| File | Read by |
|---|---|
| `plugin.json`, `mcp.json` | Codex, GitHub Copilot CLI, Cursor (Agent Plugins 1.0 format) |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` | Claude Code, Claude desktop, Cowork. Copilot CLI and Codex also accept the marketplace file. |
| `.cursor-plugin/plugin.json` | Cursor |
| `.agents/plugins/marketplace.json` | Codex |
| `gemini-extension.json` | Gemini CLI |
| `skills/chattermill-best-practices/` | All of the above, plus `npx skills` |

## Maintaining it

The skill's source of truth is the GitLab repo `chattermill/product/chattermill-mcp-skills`. To ship a new version:

```bash
./scripts/sync-skill.sh ../chattermill-mcp-skills
./scripts/bump-version.sh 1.2.0
git commit -am "Update chattermill-best-practices" && git push
```

`bump-version.sh` writes the version into all four manifests that carry one, so the agents stay in step.

To upload a release to OpenAI's plugin portal (ChatGPT and Codex), build the ZIP with:

```bash
./scripts/package-chatgpt.sh
```

It writes `dist/chattermill-chatgpt-<version>.zip`. The portal only accepts an update when the package name is its existing entry's ID, so the script swaps that ID into the ZIP's `plugin.json`. The repo keeps the name `chattermill`. Don't upload a ZIP downloaded from GitHub: it has the wrong name and includes every other agent's files.

## Support

Email [support@chattermill.com](mailto:support@chattermill.com), or read [Chattermill MCP server](https://docs.chattermill.com/en/articles/13943134-chattermill-mcp-server) in the Chattermill docs. Terms and privacy policy: [chattermill.com/legal](https://chattermill.com/legal).
