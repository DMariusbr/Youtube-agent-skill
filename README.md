# MMM Studio YouTube Agent

This repository contains the Codex plugin package and the reusable MMM Studio YouTube workflow.

## Use from ChatGPT (without Codex)

The channel-specific workflow has also been saved as the **MMM Studio YouTube Agent** Skill in the connected Composio Skills workspace. It was created and read back successfully on 2026-12-19.

In ChatGPT, use the connected Composio integration to retrieve the saved skill **MMM Studio YouTube Agent** and then run its workflow with the connected YouTube account **MMM Studio**. The skill is a reusable instruction set; YouTube access is supplied separately by the authorized YouTube connection.

**Important limitations:**
- A GitHub repository does not install itself as a ChatGPT app.
- A native ChatGPT MCP app requires a hosted public HTTPS MCP endpoint and an account/workspace that supports custom MCP connections.
- The repository's `.codex-plugin` package is for Codex and is not directly installable in ChatGPT.
- Installing the instructions does not itself change channel data. YouTube writes must be separately authorized and verified.

See [CHATGPT-USE.md](CHATGPT-USE.md) for the ChatGPT workflow and [Codex installation](#codex-plugin) below.

## Codex plugin

Install with `codex plugin marketplace add DMariusbr/Youtube-agent-skill`, then open Codex, run `/plugins`, select **MMM Studio Tools**, and install **MMM Studio YouTube Agent**.

Includes 11 YouTube creator skills from [Jakeschincariol/chatgpt-youtube-agent-skill](https://github.com/Jakeschincariol/chatgpt-youtube-agent-skill), with its MIT license retained, plus an MMM Studio workflow skill. The skills support audits, SEO, scripts, retention, editing, comments, chapters, planning, Shorts discovery and niche research.

This is a skills package, not a YouTube API server. It does not include OAuth credentials or grant channel access. Live reads and writes require a separately connected and authorized YouTube integration. No channel change occurs just by installing the plugin.
