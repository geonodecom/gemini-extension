# Geonode extension for Gemini CLI

<img src="assets/logo.png" alt="Geonode" width="96" height="96">

Give Gemini CLI web search and content collection tools. Extract pages, discover URLs, crawl sites and run batches for research and downstream analysis. The extension connects [Gemini CLI](https://geminicli.com) to the hosted Geonode MCP server at `https://mcp.geonode.com/mcp`. It is one manifest plus four agent skills, with no local code, scripts or dependencies.

[Documentation](https://docs.geonode.com/docs/scraper-api/guides/mcp/00_overview) · [Try Geonode for free](https://app.geonode.com/signup)

## Install

```bash
gemini extensions install https://github.com/geonodecom/gemini-extension
```

Gemini CLI asks for your Geonode API key during installation and stores it in the system keychain. You can skip it and add it later:

```bash
gemini extensions config geonode
```

## Access

- **Without a key**, limited keyless page extraction works: the `extract` tool fetches one page at a time.
- **With a key**, every tool is available within your plan: `search`, `extract`, `map`, `crawl`, `batch` and their job tools, plus `statistics` for usage. [Create a free Geonode account](https://app.geonode.com/signup) and copy the API key from the dashboard.

Keep the key out of chat, URLs and files you share.

## Use

Ask in plain language, for example:

- "Fetch https://example.com and summarize what is on the page."
- "Search the web for the latest Python release notes and give me the links."
- "Map https://docs.example.com and list the pages about authentication."

Run `/mcp` in Gemini CLI to see the Geonode tools and their status.

## Skills

The extension bundles four agent skills that tell Gemini when and how to use the Geonode tools. Run `/skills list` to see them.

| Skill | What it does |
|---|---|
| scrape-page | Saves a web page as clean Markdown with its source URL. |
| extract-dataset | Turns web pages into a CSV or JSON dataset with a source URL per row. |
| research-web | Answers a question from pages it actually read, with citations. |
| geonode-overview | Explains what Geonode can do, how access works, the free plan and limits. |

## What is sent and where

- **Network.** The extension talks only to `https://mcp.geonode.com/mcp`. It sends the page URLs and search queries your session asks for, with the requested options, and your API key in the `X-Api-Key` header when you set one.
- **Your account.** Calls with a key run under your Geonode account and count against its plan.
- **Local effects.** None from the extension itself: no scripts, hooks, shell commands or background processes. The skills are instruction files only.
- **Telemetry.** None.

See the [Geonode privacy policy](https://geonode.com/privacy-policy). Questions: [contact Geonode](https://geonode.com/contact). MIT license.
