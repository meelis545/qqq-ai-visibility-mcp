# RapidAPI

`openapi.json` describes the server as one JSON-RPC endpoint, `POST https://qqq.ee/mcp`, with examples for every tool, for import into RapidAPI Studio.

## Listing fields

- **Name:** QQQ AI Visibility Checker
- **Short description:** Free AI visibility check: can AI crawlers read a website, and do ChatGPT, Gemini and Perplexity cite it?
- **Category:** Data (or Tools)
- **Website:** `https://qqq.ee/en/ai-visibility-checker/`
- **Terms of use:** `https://qqq.ee/en/privacy-policy/`
- **Logo:** `https://qqq.ee/qqq-icon-400.png`
- **Base URL:** `https://qqq.ee` (not `www.qqq.ee`, which redirects and breaks POST)
- **Plan:** one free public plan. The server allows five `check_ai_visibility` calls a day per RapidAPI user; `get_public_report` and `get_tool_info` have no limit.
- **Long description:** the README of this repository, from "Free AI visibility and GEO check" to the tools table, with the links to `qqq.ee/en/mcp-server/` and the web tool.

## Steps

1. Create a RapidAPI provider account and open **Studio → Add API Project**. Import `openapi.json`.
2. Fill in the listing fields above and set the base URL to `https://qqq.ee`.
3. Under the API's gateway settings, copy the **X-RapidAPI-Proxy-Secret**. Store it on the qqq.ee Worker as `RAPIDAPI_PROXY_SECRET` (`npx wrangler secret put RAPIDAPI_PROXY_SECRET` in the site repository). With the secret in place the server counts the daily limit per RapidAPI user instead of per gateway address, and keeps only a hash of the username.
4. Every request must carry `Accept: application/json, text/event-stream`, or the server answers 406. OpenAPI 3.0 ignores Accept header parameters, so the file lists both media types under the 200 response instead. If Studio's gateway settings let you add a fixed request header sent to the target, set this Accept value there. Otherwise check that the playground and the generated code snippets send it, and add it to the endpoint's example headers.
5. Add the free plan, make the API public and test each example from the RapidAPI playground.
