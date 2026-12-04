# Recipe MCP 的开发、配置和部署

这个仓库是一个菜谱 MCP server，入口是 `recipe_server.py`。它同时提供 tools、resources 和 prompts。数据来自 TheMealDB（`https://www.themealdb.com/api/json/v1/1`），搜索结果写到仓库里的 `recipes/`。

## 依赖

课程录制时用的是 MCP Python SDK 1.x。直接 `uv add "mcp[cli]"` 现在会装到 2.x，`from mcp.server.fastmcp import FastMCP` 会失败。这个仓库把 SDK 限制在 1.30 以上、2 以下：

```bash
uv add "mcp[cli]>=1.30,<2"
```

克隆之后执行 `uv sync` 即可。锁文件已经钉在 1.30.0。Python 版本是 3.12，`runtime.txt` 写的是 `python-3.12.2`。另一个依赖是 `requests`，用来调 TheMealDB。

## 服务器怎么启动

本地和部署用的是同一种传输：Streamable HTTP。

```python
port = int(os.environ.get("PORT", 8000))
mcp = FastMCP("recipe_research", host="0.0.0.0", port=port)

if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

`host="0.0.0.0"` 让进程在部署机器上接受外部连接。`PORT` 由平台注入，本地没有这个环境变量时用 8000。路径是 `/mcp`，所以完整地址是 `http://127.0.0.1:8000/mcp`。

被注释掉的 `FastMCP("recipe_research")` 和 `mcp.run()` 是本地 stdio 写法。当前文件没有走那条路径。

## 三种 primitive

Tools 会执行动作，多数还会写文件：

- `search_recipes(dish_name, max_results=5)`：按菜名搜索，把详情存进 `recipes/<菜名>/recipes_info.json`，返回 recipe id。
- `get_recipe_details(recipe_id)`：只读已经保存的文件，不会再次请求 TheMealDB。
- `create_meal_plan(recipe_ids, plan_name)`：用已经保存的 id 生成计划，写到 `recipes/meal_plans/`。
- `search_by_first_letter(letter, max_results=5)`：按首字母搜索，结果写到 `recipes/by_letter/`。
- `get_random_recipe()`：向 TheMealDB 要一道随机菜，只返回 JSON，不落盘。
- `test_filesystem()` 和 `get_system_info()`：检查临时目录和 `recipes/` 是否可写，用来排查部署环境。

Resources 只读本地已经保存的数据：

- `recipes://cuisines`：列出菜名目录。
- `recipes://{cuisine}`：读某一个目录里的 `recipes_info.json`。
- `recipes://meal-plans`：列出 meal plan。
- `recipes://stats`：汇总本地保存了多少内容。

Prompts 是给客户端填参数的模板。填好之后，模板会要求模型去调用上面的 tools：

- `generate_recipe_search_prompt(cuisine_type, num_recipes=5)`
- `generate_meal_planning_prompt(meal_type, people_count=4, dietary_restrictions="none")`
- `generate_cooking_lesson_prompt(skill_level, technique_focus, cuisine_style="any")`
- `generate_ingredient_exploration_prompt(main_ingredient, cooking_styles="diverse", num_recipes=6)`
- `generate_cultural_cuisine_prompt(cuisine_name, cultural_context="traditional", num_recipes=5)`

## 本地开发

1. 在仓库根目录安装依赖并启动：

```bash
uv sync
uv run recipe_server.py
```

2. `mcp dev recipe_server.py` 会打开 Inspector，但会把传输锁在 stdio，看不到这个 HTTP 服务器。另开一个终端，只启动 Inspector：

```bash
npx @modelcontextprotocol/inspector
```

3. 传输选 Streamable HTTP，地址填 `http://127.0.0.1:8000/mcp`。
4. 先调用 `search_recipes`，确认 `recipes/` 里出现对应目录，再调用 `get_recipe_details`。详情工具依赖上一步写下的文件。
5. 服务器日志里如果出现 `/.well-known/oauth-...` 的 404，是客户端在探测登录。这个服务器没有做认证，404 不影响工具调用。

## 接到 Grok Build

Grok Build 不直接填 URL 来拉起这个本地进程。在 `~/.cursor/mcp.json` 里用 `mcp-remote` 去连已经跑起来的 HTTP 地址：

```json
"recipe-research": {
  "command": "npx",
  "args": [
    "mcp-remote",
    "http://127.0.0.1:8000/mcp"
  ]
}
```

保存后在 Customize 里打开这个服务器。`uv run recipe_server.py` 必须一直开着。聊天里让它搜索一道菜，能返回 recipe id，就说明客户端、`mcp-remote` 和 HTTP 服务器是通的。

## 部署

仓库里没有 Dockerfile，也没有 Render 的配置文件。部署时平台要做的事，代码里已经留了三个约定：

1. 用 `runtime.txt` 里的 Python 3.12。
2. 启动命令用 `uv run recipe_server.py`，或者等价地跑这个文件。不要用 `mcp dev`，也不要改回不带参数的 `mcp.run()`。
3. 平台会设置 `PORT`。程序读这个值并监听 `0.0.0.0`。对外地址是 `https://<你的域名>/mcp`。

README 把部署平台写成 Render，并说明这只是一次演示。

部署之后有两件事先知道：

- 服务器没有认证，而且监听所有网卡。任何人拿到 URL 都能调用全部工具，包括写文件和读取系统信息的工具。演示完就关掉服务，或者不要把 URL 公开。SDK 1.x 如果要加认证，给 `FastMCP` 传入 `token_verifier` 和 `auth=AuthSettings(...)`，并接一个真正的 OAuth 授权服务器。
- 搜索和 meal plan 写在进程本地的 `recipes/`。托管平台的磁盘通常是临时的，重新部署或重启后，新写入的文件会消失。`get_recipe_details` 和 resources 读的就是这些文件。
