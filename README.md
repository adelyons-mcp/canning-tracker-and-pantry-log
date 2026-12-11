# Canning Tracker & Pantry Log: Gemini CLI extension

Ask what's on your canning shelf, what to eat first, and what you put up this season.

Ask Gemini CLI about your own [Canning Tracker & Pantry Log](https://mcp.adelyons.com/putby) data. Read-only: it can't change anything in
the app. By [Adelyons](https://adelyons.com/).

## Install

```bash
gemini extensions install https://github.com/adelyons-mcp/canning-tracker-and-pantry-log
```

## Connect

1. In the Canning Tracker & Pantry Log app, open **Settings → Connect an AI assistant** and tap Connect. You get an 8-character
   code that works once, for ten minutes.
2. In Gemini CLI, run `/mcp auth putby`. Your browser opens the authorize page; type the code.
3. Ask in plain words. Tools: `shelf_inventory`, `use_first`, `list_batches`, `food_history`, `season_summary`, `list_ferments`, `add_batch`, `mark_jars_used`.

Disconnect any time from the same screen in the app. Some apps include this with their paid plan
or Pro; the app's Connect screen says so.

## Other assistants

The same server works in Claude, ChatGPT, the Gemini app and any MCP client: `https://mcp.adelyons.com/putby/mcp`.
Step-by-step setup: https://mcp.adelyons.com/putby#setup

## Privacy

Read-only access to your own data, only while a connection exists. The server keeps counts and
timings only, never your questions or the answers. Privacy policy: https://adelyons.com/privacy.html
· Support: dev@adelyons.com
