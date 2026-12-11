# Canning Tracker & Pantry Log

The `putby` MCP server (https://mcp.adelyons.com/putby/mcp) reads the user's own Canning Tracker & Pantry Log data, read-only:
Ask what's on your canning shelf, what to eat first, and what you put up this season.
Use its tools (`shelf_inventory`, `use_first`, `list_batches`, `food_history`, `season_summary`, `list_ferments`, `add_batch`, `mark_jars_used`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Canning Tracker & Pantry Log app (Settings → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/putby.
