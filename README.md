# Dutify power for Kiro

Connects Kiro to your Dutify workspace through the hosted Dutify MCP server at
https://mcp.dutify.ai/mcp. One connection covers Dutify Cloud (projects),
Codexum (docs), Roadmarq (feature requests and bugs) and Dutify Hub (meetings).

## What you can do

- Search, create and update tasks, comments and sprints
- Search, read, create and edit wiki pages
- List, create and update feature requests and bugs
- List and search calls, and read their transcripts and summaries

## Setup

1. Sign up at https://dutify.ai (free plan available) and create an API key:
   workspace keys in workspace settings, personal keys (`du_live_...`) in
   account settings. A personal key follows your own permissions across the
   workspaces it is allowed to use.
2. Set the key in the environment Kiro runs in:

       export DUTIFY_API_KEY="your key"

3. In Kiro, open Powers → Add Custom Power → Import power from GitHub, and
   paste `https://github.com/dutifyai/dutify-kiro-power`.
4. Ask Kiro: "Which Dutify workspaces can I access?"

Do not commit your key to a repository.

## Before you let an agent act

The server includes tools that change and delete data, send invitations,
manage workspace members and enable public page sharing. What succeeds
depends on your key's scopes and your permissions. Review tool calls before
approving them, especially anything that deletes, shares or invites.

## Support and privacy

- Support: info@dutify.ai
- Privacy policy: https://dutify.ai/privacy-policy/
- Terms of service: https://dutify.ai/terms-of-service/
