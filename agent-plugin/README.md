# PatentReply

Respond to USPTO office actions from the file wrapper: compile the record, review each rejection against the cited evidence and the MPEP, plan and draft the response with attorney approval at every gate.

This is the PatentReply package in the [Agent Plugins](https://agent-plugins.org) 1.0.0 format, for ChatGPT, Codex and GitHub Copilot. The Claude plugin is the sibling `plugin/` directory of the same repository.

## What it contains

- `plugin.json`: the manifest.
- `mcp.json`: one remote MCP server, `patentreply`, at `https://mcp.patentreply.ai/mcp/v2` over Streamable HTTP.
- `skills/oa-response/`: the office-action response methodology (version 1.1.33).
- `assets/logo.svg`.

## Install

- ChatGPT and Codex: add PatentReply from the plugin directory.
- GitHub Copilot CLI: `copilot plugin install patentreply/patentreply-mcp:agent-plugin`.

The first tool call opens your browser to sign in to your PatentReply account (OAuth 2.1; no API key is stored in this package, and none is asked for).

## What it runs, sends, and fetches

It runs nothing locally: no hooks, no scripts, no local server. The skill is prose instructions. The only network traffic is the MCP tool calls your assistant makes to `mcp.patentreply.ai`, which carry the arguments of those calls and nothing else. Server-side, PatentReply reads public USPTO records and current MPEP text for the applications you name.

## Safeguards

Attorney approval is enforced by the server: drafting tools refuse until the plan is approved on the PatentReply approval page, and a confirmation in the chat is never sign-off. The skill is methodology only; removing it does not make the workflow unsafe.

## License

Proprietary. The hosted service is governed by its [Terms](https://www.patentreply.ai/terms). Support: [patentreply.ai/documentation/help/contact](https://www.patentreply.ai/documentation/help/contact).
