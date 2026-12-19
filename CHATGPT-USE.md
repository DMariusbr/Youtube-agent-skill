# Use MMM Studio YouTube Agent from ChatGPT

## Current working route

The reusable channel workflow is saved in the connected Composio Skills workspace as **MMM Studio YouTube Agent**.

- Skill slug: `mmm-studio-youtube-agent-dabe7ece918b`
- Skill ID: `sk_a4symUQu_3DR`
- Connected YouTube account: **MMM Studio**
- Channel: [@mmm1981](https://www.youtube.com/@mmm1981)

To use it in a ChatGPT conversation with the Composio integration available:
1. Retrieve the saved skill by its exact slug.
2. Follow the workflow and channel-specific guardrails in the skill.
3. Discover YouTube tools through Composio before acting.
4. Verify the channel identity and current video data before writes.
5. For tag updates, read existing tags, merge only new relevant tags, update, and read back to verify.

## What this route does and does not do

The saved Skill provides reusable instructions and operating rules. The separately connected YouTube account provides live channel access. The Skill does not contain OAuth tokens, API keys, or credentials.

The repository itself is not a native ChatGPT app. A full custom ChatGPT MCP app would need a public HTTPS MCP server and an eligible ChatGPT account/workspace to add that custom connection. Do not represent the Codex plugin manifest as a ChatGPT-installable package.

## Channel workflow rules

- English metadata; automotive POV test drives, vehicle reviews, practical car content.
- Public long-form videos only, oldest first; exclude Shorts and livestreams unless requested.
- Add relevant tags only; preserve existing useful tags and deduplicate.
- Do not change titles, descriptions, thumbnails, visibility, or audience settings without separate explicit authorization.
- Thumbnails remain last in the project.
- Never claim background execution; report only observed completed and verified work.
