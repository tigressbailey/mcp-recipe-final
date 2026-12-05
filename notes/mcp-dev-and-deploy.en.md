# Recipe MCP: development, configuration, and deployment

This repo is a recipe MCP server. The entry point is `recipe_server.py`. It exposes tools, resources, and prompts. Recipe data comes from TheMealDB (`https://www.themealdb.com/api/json/v1/1`). Search results are written under `recipes/` in the repo.

## Dependencies

The course was recorded against MCP Python SDK 1.x. A plain `uv add "mcp[cli]"` now installs 2.x, and `from mcp.server.fastmcp import FastMCP` fails. This repo keeps the SDK at 1.30 or newer, and below 2:

```bash
uv add "mcp[cli]>=1.30,<2"
```

After cloning, run `uv sync`. The lockfile already pins 1.30.0. Python is 3.12, and `runtime.txt` says `python-3.12.2`. The other dependency is `requests`, used to call TheMealDB.

## How the server starts

Local runs and deployment use the same transport: Streamable HTTP.

```python
port = int(os.environ.get("PORT", 8000))
mcp = FastMCP("recipe_research", host="0.0.0.0", port=port)

if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

`host="0.0.0.0"` makes the process accept connections from outside the machine. The platform injects `PORT`. Locally, with that variable unset, the port is 8000. The path is `/mcp`, so the full URL is `http://127.0.0.1:8000/mcp`.

The commented-out `FastMCP("recipe_research")` and `mcp.run()` are the local stdio form. The current file does not use that path.

## The three primitives

Tools perform actions. Most of them also write files:

- `search_recipes(dish_name, max_results=5)` searches by dish name, saves details to `recipes/<dish>/recipes_info.json`, and returns recipe ids.
- `get_recipe_details(recipe_id)` reads a file that was already saved. It does not call TheMealDB again.
- `create_meal_plan(recipe_ids, plan_name)` builds a plan from saved ids and writes it under `recipes/meal_plans/`.
- `search_by_first_letter(letter, max_results=5)` searches by first letter and writes the result under `recipes/by_letter/`.
- `get_random_recipe()` asks TheMealDB for one random meal and returns JSON. It does not save a file.
- `test_filesystem()` and `get_system_info()` check the temp directory and whether `recipes/` is writable. Use them when a deploy environment misbehaves.

Resources only read data that is already saved locally:

- `recipes://cuisines` lists the dish folders.
- `recipes://{cuisine}` reads `recipes_info.json` in one folder.
- `recipes://meal-plans` lists meal plans.
- `recipes://stats` summarizes how much has been saved.

Prompts are templates the client fills in. Once filled, the template tells the model to call the tools above:

- `generate_recipe_search_prompt(cuisine_type, num_recipes=5)`
- `generate_meal_planning_prompt(meal_type, people_count=4, dietary_restrictions="none")`
- `generate_cooking_lesson_prompt(skill_level, technique_focus, cuisine_style="any")`
- `generate_ingredient_exploration_prompt(main_ingredient, cooking_styles="diverse", num_recipes=6)`
- `generate_cultural_cuisine_prompt(cuisine_name, cultural_context="traditional", num_recipes=5)`

## Local development

1. From the repo root, install dependencies and start the server:

```bash
uv sync
uv run recipe_server.py
```

2. `mcp dev recipe_server.py` opens the Inspector, but it locks the transport to stdio, so that session never reaches this HTTP server. In a second terminal, start the Inspector by itself:

```bash
npx @modelcontextprotocol/inspector
```

3. Choose Streamable HTTP and set the URL to `http://127.0.0.1:8000/mcp`.
4. Call `search_recipes` first and confirm a new folder appears under `recipes/`. Then call `get_recipe_details`. The details tool depends on the file written in the previous step.
5. A 404 for `/.well-known/oauth-...` in the server log means the client is probing for a login endpoint. This server has no authentication. The 404 does not block tool calls.

## Connect it to Grok Build

Grok Build does not start this local process from a URL field. Point `mcp-remote` at the HTTP server that is already running. Add this to `~/.cursor/mcp.json`:

```json
"recipe-research": {
  "command": "npx",
  "args": [
    "mcp-remote",
    "http://127.0.0.1:8000/mcp"
  ]
}
```

After saving, enable the server in Customize. Leave `uv run recipe_server.py` running. Ask the chat to search for a dish. A returned recipe id means the client, `mcp-remote`, and the HTTP server are connected.

## Deployment

The repo has no Dockerfile and no Render config file. The code already states three things the platform needs:

1. Use Python 3.12 from `runtime.txt`.
2. Start with `uv run recipe_server.py`, or an equivalent command that runs this file. `mcp dev` locks the Inspector to stdio. A bare `mcp.run()` speaks stdio and ignores `PORT`.
3. The platform sets `PORT`. The program reads it and listens on `0.0.0.0`. The public URL is `https://<your-domain>/mcp`.

The README names Render as the deploy target and treats that deploy as a demo.

Two facts matter after it is online:

- The server has no authentication and listens on every interface. Anyone with the URL can call every tool, including the tools that write files and report system info. Shut the service down after the demo, or keep the URL private. On SDK 1.x, pass `token_verifier` and `auth=AuthSettings(...)` into `FastMCP` and back them with a real OAuth authorization server.
- Search results and meal plans are written to the local `recipes/` directory of the process. Disks on hosted platforms are usually ephemeral, so files written after deploy disappear on restart or redeploy. `get_recipe_details` and the resources read those files.
