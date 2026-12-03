# Postman

`qqq-ai-visibility-mcp.postman_collection.json` is a Postman collection (v2.1) for the server at `https://qqq.ee/mcp`: initialize, list tools, `check_ai_visibility`, `get_public_report` and `get_tool_info`, each a plain POST with a JSON-RPC body. Set the `domain` collection variable before sending the check. Every request sends `Accept: application/json, text/event-stream`; without it the server answers 406.

## Publishing on the Postman API Network

The backlink on the API Network is the website field of the team's public profile (`postman.com/<team>`).

1. In Postman, create a team (for example "QQQ"), open the team's public profile and set the name, logo (`https://qqq.ee/qqq-icon-400.png`), description and website `https://qqq.ee/en/`.
2. Create a workspace "QQQ AI Visibility Checker" and import this collection.
3. Add an MCP request to the collection: **New → MCP**, type **HTTP**, URL `https://qqq.ee/mcp`, no authentication. Name it "QQQ AI Visibility Checker (remote MCP)".
4. Change the workspace to **Public**. Postman's Secret Scanner checks it first; the collection holds no secrets.
5. Post a workspace update announcing the MCP server, so it shows in the API Network feed.
6. Optional: Public API Network → Settings → **Postman verification**. Prove ownership of qqq.ee, then submit for review. Verified teams' MCP collections appear under **Verified Servers** in the [MCP catalog](https://www.postman.com/explore/mcp-servers).

Docs: [Promote your MCP server](https://learning.postman.com/docs/postman-ai/mcp-servers/promote), [Verify your team](https://learning.postman.com/docs/postman-api-network/showcase/prepare/verify-publisher-team/).
