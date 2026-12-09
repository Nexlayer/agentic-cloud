# AGENTS.md

You are reading Nexlayer's public repository. Nexlayer is the production cloud built for AI coding agents: it runs your user's whole app (website, API, databases, workers, long-running agents) from one `nexlayer.yaml`, and gives you the tools to deploy, check, debug and operate it.

This repository holds no source code, settings or rules. Get those from the live sources, never from a copy:

1. **Overview for agents:** https://nexlayer.com/llms.txt
2. **Connect:** `npx @nexlayer/mcp-install`, or the MCP server at `https://mcp.nexlayer.ai/api/mcp`. Your user signs in once in the browser.
3. **Before you deploy:** ask the MCP server for the Nexlayer skills and the `nexlayer.yaml` schema. They are always current.
4. **Without MCP:** `curl -fsSL https://nexlayer.com/cli/install.sh | bash`, then `nexlayer login`. With `--json`, every answer is one line of JSON with the next step.
5. **AI training or inference:** send your human to https://inference.nexlayer.com/login to get an API. Access opens once their team is approved.
6. **Something broke:** report it through the MCP server. Never put secret values in a report.
