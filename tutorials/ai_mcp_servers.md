# Building MCP Servers

An agronomist opens Claude Code and asks: *"Which emitter is installed on North block?"* The answer is in your `registry-service`, but Claude Code doesn't know your registry exists.

Your own field assistant does know, because you wrote a Python function and a JSON description for every tool. If the agronomist's agent needs the same tools, someone has to write them again.

In the [MCP tutorial](ai_mcp.md) you connected Claude Code to servers that GitHub and AWS wrote. Now you write the server: `registry-service` will offer its own tools, and any agent can connect to it.

```text
 ┌──────────────────┐
 │ Claude Code      │ ──┐
 └──────────────────┘   │  POST /mcp   ┌────────────────────┐
                        ├────────────► │  registry-service  │ ──► DB
 ┌──────────────────┐   │              │  :8000             │
 │ Field assistant  │ ──┘              │                    │
 │ (LangGraph)      │                  │                    │
 └──────────────────┘                  │                    │
 ┌──────────────────┐   /v1/plots ...  │                    │
 │ Frontend         │ ───────────────► │                    │
 └──────────────────┘                  └────────────────────┘
```

The frontend keeps using the REST API (the regular `/v1/...` endpoints). Agents use `/mcp`. Both reach the same code and the same database.

## From FastAPI to MCP

Install it in `services/registry-service`:

```bash
uv add "fastmcp>=4.2,<5"
```

Create `mcp_server.py` next to `main.py`:

```python
from fastmcp import FastMCP

from main import app as api

mcp = FastMCP.from_fastapi(api, name="agropilot-registry")

app = mcp.http_app(path="/mcp")   # the MCP server, at /mcp
app.mount("/", api)               # every other path: the same REST API as before
```

You didn't change `main.py`. You only start a different file, `mcp_server` instead of `main`:

```bash
uv run uvicorn mcp_server:app --host 127.0.0.1 --port 8000
```



## Expose only some of the endpoints

We'll mark the endpoints that agents may use with a FastAPI **tag** (a label on an endpoint), and hide all the others.

In `main.py`, add three things to each endpoint you want to expose: the tag, a short `operation_id`, and a docstring. The body of the function stays as it is:

```python
@app.get("/v1/plots/{plot_id}", operation_id="get_plot", tags=["agent"])
def get_plot(plot_id: str) -> Plot:
    """One plot: its crop, area, soil and the emitter installed on it."""
    ...


@app.get("/v1/emitters", operation_id="list_emitters", tags=["agent"])
def list_emitters() -> list[Emitter]:
    """The emitters a plot can have, with their flow in litres per hour."""
    ...
```

In `mcp_server.py`, add `route_maps`, a list of rules that say what to do with each endpoint:

```python
from fastmcp import FastMCP
from fastmcp.server.providers.openapi import MCPType, RouteMap

from main import app as api

mcp = FastMCP.from_fastapi(
    api,
    name="agropilot-registry",
    route_maps=[
        RouteMap(tags={"agent"}, mcp_type=MCPType.TOOL),   # tagged "agent": a tool
        RouteMap(mcp_type=MCPType.EXCLUDE),                # everything else: hidden
    ],
)

app = mcp.http_app(path="/mcp")   # the MCP server, at /mcp
app.mount("/", api)               # every other path: the same REST API as before
```

For each endpoint, FastMCP goes over the rules from top to bottom and uses the **first one that matches**. The last rule has no conditions, so it matches everything that's left.


## Connect Claude Code

Add your server to `.mcp.json`, next to `github` and `aws`:

```json
"registry": {
  "type": "http",
  "url": "http://127.0.0.1:8000/mcp"
}
```

Restart the Claude Code session, approve the server, and check in `/mcp` that it's connected, with 3 tools. Then ask:

> Which emitters can I install on a plot, and which one has the highest flow?

You should see a call to `list_emitters`, and the answer 2.0 L/h.

## Connect the LangGraph agent

We continue from **Step 2** of the [LangGraph tutorial](ai_agents_langgraph.md), the agent with `get_plan`, `change_emitter`, and the `approval` node.

`get_plan` belongs to `planner-service`, so the planner needs an MCP server too. It's the same `mcp_server.py`, with another `name`, and one tagged endpoint:

```python
@app.get("/v1/plots/{plot_id}/plan", operation_id="get_plan", tags=["agent"])
def get_plan(plot_id: str, days: int = Query(7, ge=1, le=7)):
    """The irrigation plan of a plot, starting today: run_minutes and litres per day."""
    ...
```


The rules stay in the graph, because the server doesn't know which grower is asking, or whether they confirmed.

`load_farm` stays a plain HTTP call, because no model is involved. It always runs, with the same request. MCP is for calls that the **model** chooses.

### Let your coding agent do it

> Move the field assistant's tools to MCP, with the `Client` from `fastmcp` (`>=4.2,<5`).
> - Load the tools on startup from `http://127.0.0.1:8000/mcp` and `http://127.0.0.1:8002/mcp`, instead of `TOOLS` and `FUNCTIONS`.
> - The registry needs a `change_emitter` tool: add an endpoint that changes only the emitter, and tag it `agent`.
> - Replace `RISKY` with `SAFE = {"get_plan", "get_plot", "list_emitters"}`. Any other tool goes through `approval`.
> - Keep the farm check in the `tools` node. Don't change anything else in the graph.

Read the diff before you accept it.


### Try it

Start `registry-service` and `planner-service` with `mcp_server:app`, then the agent:

1. *"How long do I water North block today?"* You should see `[tool] get_plan`.
2. *"We replaced the emitters on East block with the 2.0 L/h ones."* The agent should ask you to confirm `change_emitter` with `dripnet-pc-2.0`. Before this change it had no way to look up the id.


# Exercises


### :pencil2: Test what you expose

One wrong tag gives every agent a new tool. A test in CI catches it before the merge.

`Client` can connect directly to the `mcp` object, without starting a server. Create `tests/test_mcp.py` in `registry-service`:

```python
import asyncio

from fastmcp import Client

from mcp_server import mcp


def test_agents_see_only_these_tools():
    async def names():
        async with Client(mcp) as client:
            return {tool.name for tool in await client.list_tools()}

    assert asyncio.run(names()) == {"get_plot", "list_emitters", "change_emitter"}
```

Run it. It should pass.

