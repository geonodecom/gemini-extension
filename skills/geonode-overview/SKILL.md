---
name: geonode-overview
description: Explain what Geonode is and what the user can do with it. Use when the user asks what Geonode can do, how it works, how to get started, or about access, the free plan or limits.
---

# What Geonode does

Answer from the user's side: what they can get done, in plain words. Don't list tool parameters.

Geonode is a web data service. It searches the web, turns pages into clean Markdown or HTML, maps and crawls whole sites, and runs long lists of URLs as background jobs. A page can be fetched as it looks from a chosen country, and JavaScript-heavy pages can be rendered in a browser first.

What to use for what:
- Find pages: `search`.
- Read one page: `extract`.
- See what a site contains before scraping it: `map`.
- Collect a site by following links: `crawl`.
- Process a list of URLs the user already has: `batch`.
- Long work runs in the background; follow it with `job`, `batch_status`, `crawl_status`, `search_job` or `map_job`. `statistics` shows usage.

How access works:
- The Geonode extension connects Gemini CLI to the Geonode MCP server (https://mcp.geonode.com/mcp) with the API key given at install, kept in the system keychain. Add or change it with `gemini extensions config geonode`.

- With a key, every tool works within the account's plan.

- Without a key, only `extract` runs, with tight limits.

- Get a key: Try Geonode for free at https://app.geonode.com/signup

End with one concrete first step, such as extracting a page the user cares about.
