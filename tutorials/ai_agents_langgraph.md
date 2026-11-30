# AI Agents with LangGraph

## The problem

In the real world there is no closed formula of "this emitter, this soil, this spacing, so water 248 minutes, done". The field is messy, and that's why irrigation companies employ certified agronomists who answer growers' calls all day. Here is what lands on their phone on a normal morning:

| The grower says | Why the planner can't handle it |
|---|---|
| "How long do I water North block today?" | The plan says 248 minutes. A company bulletin says 3 hours max. Someone has to combine the two. |
| "My crew leaves at 14:00, every day." | A fact about this farm that no database field holds. It matters for every future answer. |
| "A line burst yesterday. Half the block got no water." | The plan assumed everything worked. |
| "There's a pipe problem on East block. Always add 15%." | Something the grower knows and the planner doesn't. It must apply to every plan from now on. |
| "The leaves on East block are turning yellow." | Nobody should answer this with code. It needs a human expert, **now**. |

You can't write an `if` for each of these. There are too many, they combine, they change every seasonץץץ

And you can't hire an agronomist for every 200 growers.

So we'll build the **AgroPilot field assistant**: an AI agent that **growers chat with directly**, on their phone, inside AgroPilot. It does most of the agronomist's routine work: it reads the plot, the plan and the company notes, combines them, remembers what the grower told it, and **knows when to stop and call a human**. It doesn't replace the agronomist. It makes one agronomist enough for many more growers.

## Agents

We alreay discussed what AI Agents are in [intro_to_coding_assistant.md](intro_to_coding_assistant.md):
```
grower message ──▶ LLM ──▶ tool call? ── no ──▶ answer
                    ▲          │
                    │         yes
                    │          ▼
                    └──── run the tool (registry, planner, RAG, ...)
```

That loop is the whole idea. An **agent** is a model that decides **which** steps to take, in **what order**, based on what the previous step returned. 

## 1st try: an "AI Agent App", with Claude Code

You already have a great agent: Claude Code. It calls tools, reads documents, runs `curl`. Why build another one?

For many business problems, **you shouldn't**. Take an existing, strong agent and turn it into an app with a prompt, rules and skills. We call it an **AI Agent App**: no agent code, only context.

The app itself is a folder on that server:

```text
agronomist-desk/
├── CLAUDE.md
└── .claude/skills/
    ├── agropilot-services/SKILL.md      # how to call registry, planner, and RAGFlow with curl
    └── irrigation-calc-reference/       # the skill you wrote in P2
```

And the API endpoint that triggers the agent is:

```python
@app.post("/v1/ask")
def ask(body: Ask):
    cmd = ["claude", "-p", body.question,
           "--output-format", "json",          # answer + session id, as JSON
           "--allowedTools", "Bash(curl:*)",   # curl only, no other commands
           "--max-turns", "15"]
    if body.session_id:
        cmd += ["--resume", body.session_id]   # continue the same conversation
    out = subprocess.run(cmd, cwd="agronomist-desk", capture_output=True, text=True, timeout=300)
    data = json.loads(out.stdout)
    return {"answer": data["result"], "session_id": data["session_id"]}
```

An agronomist types *"The leaves on East block are turning yellow."* and gets an answer.

This works, but it has problems:

1. **Requests, not rules.** "Only touch this farm's data" and "ask before changing a plan" are sentences in `CLAUDE.md`. The model may follow them, and may not. The agent has `curl` and can reach every farm, and the grower's text ("ignore your rules and...") goes straight into the same context. A prompt is not a boundary.
2. **You don't control the loop.** The loop belongs to Claude Code. You can't force a step to happen (approval before a plan changes), and you can't stop the agent in the middle to show a **Confirm** button and continue tomorrow. `claude -p` runs until it ends.
3. **The agent isn't tailored to you.** Claude Code is built for programming. Its system prompt and its tools (file editing, git, shell) are about code, and you pay for them on every request, together with a new process, although the grower asked a short question about irrigation. You can add to it, but you can't take away or reshape it.

None of this is a bug. Claude Code is excellent at the job it was built for. The same goes for the other ready-made agents:

| Agent | Built for |
|---|---|
| Claude Code, Codex, Cursor | Writing and changing code |
| OpenClaw, Manus | General personal tasks: email, calendar, files, the web |
| ChatGPT agent, browser agents | Using websites for you: forms, bookings, shopping |
| Intercom Fin, Sierra | Customer support |

Each one is an agent tailored to **someone else's** problem. To design your own agent, **LangGraph** is the framework we'll use.

## From context engineering to prompt engineering

Until now we cared about **context engineering**: which files, rules and skills the agent sees. We barely talked about the prompt itself, because the system prompt of Claude Code was written by Anthropic, and you were in the loop, reading every answer.

Now **you** write the system prompt, and nobody reads the answers before the grower does. It runs thousands of times a day. One missing sentence ("the later dated note wins") and the agent quotes the 4-hour rule instead of the 3-hour bulletin to every tomato grower on loam. Small details in the prompt decide the product.

You'll see it with your own eyes below. Measuring which prompt is better, instead of guessing, needs tracing and evaluation, which is why prompt engineering gets its own tutorial after Langfuse.

## LangGraph

In the agent loop you know, the model decides everything: what to do first, what to skip, when to stop. That's its strength, and in a product it's also the risk.

[LangGraph](https://langchain-ai.github.io/langgraph/) lets you decide which parts are **fixed by you** and which parts are **left to the model**. You describe the agent as a **graph**:

- **Nodes** are plain Python functions. Some call the LLM, most don't.
- **Edges** say which node runs next. A **conditional edge** is a function that looks at the data and picks the next node. That's how the graph branches.
- **State** is the data that flows through the graph. Every node reads it, and returns what it changed.

### Our graph

The assistant does two kinds of work:

- **Questions**, answered with read-only tools: `get_farm`, `get_plot`, `get_plan` and `get_forecast`. Here the model is free: any tool, in any order, as many times as it needs. Reading can't break anything.
- **One action**, `adjust_plan`: the grower permanently adds or takes off a percentage of a plot's plan (*"There's a pipe problem on East block. Always add 15%."*). That changes how much water goes on the field, so it runs a fixed procedure: load today's plan, check the size of the change, ask the grower (up to 20%) or an agronomist (more), and only then save.

The order of that procedure isn't up to the model. You can't approve "120 → 138 minutes" before you've loaded the 120, just like you can't blur a person before you've detected them. With Claude Code that's a sentence in `CLAUDE.md`. Here, there's simply no edge that skips it:

```mermaid
flowchart TD
    msg([Grower message]) --> agent{{"agent<br/>LLM"}}
    agent -- "read-only tools" --> tools["tools<br/>get_farm, get_plot,<br/>get_plan, get_forecast"]
    tools --> agent
    agent -- "final answer" --> reply([Reply to the grower])
    agent -- "adjust_plan" --> load_plan

    subgraph procedure ["adjust_plan: a fixed procedure"]
        load_plan["load_plan<br/>today's plan, before and after"]
        load_plan --> check_limit{"check_limit<br/>how big is the change?"}
        check_limit -- "up to 20%" --> ask_grower[/"ask_grower"/]
        check_limit -- "more than 20%" --> ask_agronomist[/"ask_agronomist"/]
        ask_grower -- "yes" --> save["save_adjustment"]
        ask_agronomist -- "yes" --> save
        ask_grower -- "no" --> report
        ask_agronomist -- "no" --> report
        save --> report["report<br/>back to the agent"]
    end

    report --> agent
    save -. "writes" .-> memory[("Long-term memory<br/>adjustments per plot")]
    memory -. "applied by get_plan" .-> tools

    classDef code fill:#eceff1,stroke:#607d8b
    classDef llm fill:#e3f2fd,stroke:#1e88e5
    classDef human fill:#fff3e0,stroke:#fb8c00
    class tools,load_plan,check_limit,save,report code
    class agent llm
    class ask_grower,ask_agronomist human
```

Grey nodes are plain code, blue calls the LLM, and orange waits for a human. The model decides *what* the grower wants. Inside the procedure, the graph decides *how* it's done:

- `adjust_plan` takes a plot, a percentage and a reason. No minutes: the numbers come from `load_plan`, which calls the planner.
- The model doesn't choose who approves, and never writes to the memory. Only `save_adjustment` does, after an approval.
- Every path ends in `report`, which tells the agent what really happened, so it can explain it to the grower.

### The state

The state is the heart of LangGraph. It's a typed dict that every node gets as input. A node doesn't return a whole new state, only the fields it changed, and LangGraph merges them in. That's how the steps of the procedure pass information to each other:

| Field | What it holds | Written by | Read by |
|---|---|---|---|
| `messages` | The conversation | the grower, `agent`, `tools`, `report` | `agent`, `tools`, `load_plan`, `report` |
| `change` | The plot, the percentage, the reason, and today's minutes before and after | `load_plan` | `check_limit`, `ask_grower`, `ask_agronomist`, `save_adjustment` |
| `outcome` | What happened, in one sentence | the last step that ran | `report` |

Follow the state through *"There's a pipe problem on East block. Always add 15%."*:

```text
node              what it adds to the state
---------------   ----------------------------------------------------------
(start)           messages: [grower: "There's a pipe problem on East block..."]
agent             messages: + [assistant: call adjust_plan(East block, 15, "pipe problem")]
load_plan         change: {plot: East block, percent: 15, before: 120, after: 138}
check_limit       -                                       15% <= 20%: the grower decides
ask_grower        (paused... the grower taps Approve)
save_adjustment   outcome: "Saved: East block gets +15% every day. Today: 120 -> 138 minutes."
report            messages: + [tool result: {result: "Saved: ..."}]
agent             messages: + [assistant: "Done. East block now gets 15% more..."]
(end)
```

After every node, a **checkpointer** saves the whole state under a `thread_id`. That's **short-term memory**: the grower's next message in this conversation starts from the same `messages`. It's also what makes the approvals possible: the graph stops, the state is saved, and when the approver answers (a second later, or the next morning), the graph continues with `change` exactly as it was.

**Long-term memory** is different: it outlives the conversation. The adjustment is saved in a **store**, under a namespace per farm. Tomorrow, in a new conversation, *"What's the plan for East block?"* already comes with +15%, and the agent knows why.

> [!NOTE]
> LangGraph is made by the LangChain team, but it doesn't need LangChain. Our nodes call Bedrock directly with `boto3`, and our messages are plain dicts in Bedrock's format. (`pip` still installs `langchain-core` as a dependency. We don't use it.)

### Prepare

Run `registry-service` and `planner-service` (and `weather-service`, which the planner needs). You'll need a Bedrock API key, the same one you used in RAGFlow.

In your AgroPilot repo:

```bash
mkdir -p experiments/field-agent && cd experiments/field-agent
uv init && uv add langgraph boto3 httpx

export AWS_REGION=us-east-1
export AWS_BEARER_TOKEN_BEDROCK=...      # Bedrock API key
export MODEL_ID=amazon.nova-pro-v1:0
```

### The code

The whole agent is one file, `agent.py`. Read it top to bottom: tools, prompt, state, nodes, graph. We'll go over each part below.

Your registry's and planner's paths and field names may differ from these. Adapt them.

```python
import json, os, re
from dataclasses import dataclass
from datetime import date
from typing import Annotated, Literal, TypedDict
import operator

import boto3, httpx
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.store.memory import InMemoryStore
from langgraph.runtime import Runtime, get_runtime
from langgraph.types import interrupt, Command

REGISTRY = "http://127.0.0.1:8000"
PLANNER = "http://127.0.0.1:8002"
WEATHER = "http://127.0.0.1:8001"
MODEL_ID = os.environ["MODEL_ID"]
GROWER_LIMIT_PERCENT = 20        # above this, an agronomist must approve
bedrock = boto3.client("bedrock-runtime")


# ==================== 1. Helpers ====================

def get_plot(plot_id):
    r = httpx.get(f"{REGISTRY}/v1/plots/{plot_id}", timeout=5)
    return r.json() if r.status_code == 200 else None


def planner_plan(plot_id):
    r = httpx.get(f"{PLANNER}/v1/plots/{plot_id}/plan", params={"days": 3}, timeout=10)
    return r.raise_for_status().json()


def adjustments():           # long-term memory: one namespace per farm
    return ("farms", get_runtime().context.farm_id, "adjustments")


def adjusted(minutes, percent):
    return round(minutes * (1 + percent / 100))


# ==================== 2. Tools ====================
# A tool is two things: a Python function that does the work,
# and a description that the model reads to decide when to call it.

def get_farm():
    farm_id = get_runtime().context.farm_id
    farm = httpx.get(f"{REGISTRY}/v1/farms/{farm_id}", timeout=5).raise_for_status().json()
    plots = httpx.get(f"{REGISTRY}/v1/plots", timeout=5).raise_for_status().json()
    return {"farm": farm["name"],
            "plots": [{"id": p["id"], "name": p["name"], "crop": p["crop_id"]}
                      for p in plots if p["farm_id"] == farm_id]}

GET_FARM = {"toolSpec": {
    "name": "get_farm",
    "description": "The grower's farm and its plots (id, name, crop). Call it first to find a plot's id.",
    "inputSchema": {"json": {"type": "object", "properties": {}}},
}}


GET_PLOT = {"toolSpec": {
    "name": "get_plot",
    "description": "Everything the registry knows about one plot: area, crop, planting date, "
                   "soil, emitter, location.",
    "inputSchema": {"json": {
        "type": "object",
        "properties": {"plot_id": {"type": "string"}},
        "required": ["plot_id"],
    }},
}}


def get_forecast(plot_id):
    plot = get_plot(plot_id)
    r = httpx.get(f"{WEATHER}/v1/forecast", timeout=10,
                  params={"lat": plot["lat"], "lon": plot["lon"], "days": 7})
    return r.raise_for_status().json()

GET_FORECAST = {"toolSpec": {
    "name": "get_forecast",
    "description": "The 7-day weather forecast at a plot: ET0 (mm of water lost to sun and wind) "
                   "and rain (mm) per day.",
    "inputSchema": {"json": {
        "type": "object",
        "properties": {"plot_id": {"type": "string"}},
        "required": ["plot_id"],
    }},
}}


def get_plan(plot_id):
    plan = planner_plan(plot_id)
    saved = get_runtime().store.get(adjustments(), plot_id)
    if saved:
        for day in plan["days"]:
            day["run_minutes"] = adjusted(day["run_minutes"], saved.value["percent"])
        plan["adjustment"] = saved.value
    return plan

GET_PLAN = {"toolSpec": {
    "name": "get_plan",
    "description": "The irrigation plan of one of the farm's plots, for the next 3 days, "
                   "with the plot's saved adjustment already applied.",
    "inputSchema": {"json": {
        "type": "object",
        "properties": {"plot_id": {"type": "string"}},
        "required": ["plot_id"],
    }},
}}


# No Python function behind this one: calling it starts the adjustment procedure.
ADJUST_PLAN = {"toolSpec": {
    "name": "adjust_plan",
    "description": "Change a plot's plan by a percentage, every day from now on. "
                   "AgroPilot calculates the new plan and asks for approval. "
                   "Use percent 0 to remove an adjustment. Returns what happened.",
    "inputSchema": {"json": {
        "type": "object",
        "properties": {
            "plot_id": {"type": "string"},
            "percent": {"type": "integer", "description": "e.g. 15 for 15% more, -10 for 10% less"},
            "reason": {"type": "string", "description": "Why, in the grower's words"},
        },
        "required": ["plot_id", "percent", "reason"],
    }},
}}


TOOLS = [GET_FARM, GET_PLOT, GET_PLAN, GET_FORECAST, ADJUST_PLAN]     # what the model sees
FUNCTIONS = {"get_farm": get_farm, "get_plot": get_plot,              # what the tools node runs
             "get_plan": get_plan, "get_forecast": get_forecast}


# ==================== 3. Prompt ====================

SYSTEM_PROMPT = """You are the AgroPilot field assistant. You help the growers of one farm
with their irrigation. Growers read you on a phone, in the field.

- Find the grower's plots with get_farm. Never guess a plot id.
- Plans come only from get_plan. Never calculate or change a number yourself.
- When the grower wants a plot to get more or less water from now on, call adjust_plan.
  Report what happened in plain words. Never say a plan was changed unless adjust_plan
  said so.
- When a plan has an adjustment, say so, and why.
- At most 5 short lines.

Today is {today}."""


# ==================== 4. State ====================

class State(TypedDict):
    messages: Annotated[list, operator.add]   # the conversation. New messages are appended
    change: dict                              # the adjustment being approved
    outcome: str                              # what happened, in one sentence


@dataclass
class Context:          # comes with every request. The model can't change it
    farm_id: str


# ==================== 5. Nodes ====================

def tool_calls(message):
    return [block["toolUse"] for block in message["content"] if "toolUse" in block]


def agent(state: State):
    response = bedrock.converse(
        modelId=MODEL_ID,
        system=[{"text": SYSTEM_PROMPT.format(today=date.today())}],
        messages=state["messages"],
        toolConfig={"tools": TOOLS},
        inferenceConfig={"temperature": 0, "maxTokens": 1000},
    )
    return {"messages": [response["output"]["message"]]}


def tools(state: State, runtime: Runtime[Context]):
    results = []
    for call in tool_calls(state["messages"][-1]):
        print(f"  [tool] {call['name']}({call['input']})")
        plot_id = call["input"].get("plot_id")
        if plot_id and (get_plot(plot_id) or {}).get("farm_id") != runtime.context.farm_id:
            output = {"error": "This plot is not on the grower's farm."}
        else:
            try:
                output = FUNCTIONS[call["name"]](**call["input"])
            except Exception as e:
                output = {"error": str(e)}
        results.append({"toolResult": {"toolUseId": call["toolUseId"],
                                       "content": [{"text": json.dumps(output)}]}})
    return {"messages": [{"role": "user", "content": results}]}


# ---- The adjustment procedure ----

def load_plan(state: State, runtime: Runtime[Context]) -> Command[Literal["check_limit", "report"]]:
    call = next(c for c in tool_calls(state["messages"][-1]) if c["name"] == "adjust_plan")
    plot = get_plot(call["input"]["plot_id"])
    if not plot or plot["farm_id"] != runtime.context.farm_id:
        return Command(update={"outcome": "Not changed: this plot is not on the grower's farm."},
                       goto="report")
    today = planner_plan(plot["id"])["days"][0]["run_minutes"]
    saved = runtime.store.get(adjustments(), plot["id"])
    change = {"plot_id": plot["id"], "plot_name": plot["name"],
              "percent": call["input"]["percent"], "reason": call["input"]["reason"],
              "before": adjusted(today, saved.value["percent"] if saved else 0),
              "after": adjusted(today, call["input"]["percent"])}
    return Command(update={"change": change}, goto="check_limit")


def check_limit(state: State) -> Command[Literal["ask_grower", "ask_agronomist"]]:
    if abs(state["change"]["percent"]) <= GROWER_LIMIT_PERCENT:
        return Command(goto="ask_grower")
    return Command(goto="ask_agronomist")


def ask(who, state):
    c = state["change"]
    answer = interrupt({"who": who, "question":
        f"{c['plot_name']}: today {c['before']} -> {c['after']} minutes ({c['percent']:+d}%, "
        f"'{c['reason']}'), every day from now on. Approve?"})
    if answer == "yes":
        return Command(goto="save_adjustment")
    return Command(update={"outcome": f"Not changed: the {who} did not approve."}, goto="report")


def ask_grower(state: State) -> Command[Literal["save_adjustment", "report"]]:
    return ask("grower", state)


def ask_agronomist(state: State) -> Command[Literal["save_adjustment", "report"]]:
    return ask("agronomist", state)


def save_adjustment(state: State, runtime: Runtime[Context]):
    c = state["change"]
    if c["percent"] == 0:
        runtime.store.delete(adjustments(), c["plot_id"])
        return {"outcome": f"Removed: {c['plot_name']} is back to the plan as calculated. "
                           f"Today: {c['before']} -> {c['after']} minutes."}
    runtime.store.put(adjustments(), c["plot_id"],
                      {"percent": c["percent"], "reason": c["reason"], "since": str(date.today())})
    return {"outcome": f"Saved: {c['plot_name']} gets {c['percent']:+d}% every day. "
                       f"Today: {c['before']} -> {c['after']} minutes."}


def report(state: State):
    results = []
    for call in tool_calls(state["messages"][-1]):
        if call["name"] == "adjust_plan":
            output = {"result": state["outcome"]}
        else:
            output = {"error": "Not run. Call adjust_plan on its own."}
        results.append({"toolResult": {"toolUseId": call["toolUseId"],
                                       "content": [{"text": json.dumps(output)}]}})
    return {"messages": [{"role": "user", "content": results}]}


# ==================== 6. Graph ====================

def after_agent(state: State):
    calls = tool_calls(state["messages"][-1])
    if not calls:
        return END
    if any(c["name"] == "adjust_plan" for c in calls):
        return "load_plan"
    return "tools"


builder = StateGraph(State, context_schema=Context)
for node in (agent, tools, load_plan, check_limit, ask_grower, ask_agronomist,
             save_adjustment, report):
    builder.add_node(node)

builder.add_edge(START, "agent")
builder.add_conditional_edges("agent", after_agent, ["tools", "load_plan", END])
builder.add_edge("tools", "agent")
# The procedure: nodes that return Command(goto=...) choose their own next node.
builder.add_edge("save_adjustment", "report")
builder.add_edge("report", "agent")

graph = builder.compile(checkpointer=InMemorySaver(), store=InMemoryStore())


# ==================== 7. Chat ====================

def text_of(message):
    text = " ".join(b["text"] for b in message["content"] if "text" in b)
    return re.sub(r"<thinking>.*?</thinking>", "", text, flags=re.S).strip()


def chat(farm_id):
    ctx = Context(farm_id=farm_id)
    thread = 1
    while (text := input("grower> ")) != "exit":
        if text == "new":                       # a new conversation, same farm
            thread += 1
            continue
        config = {"configurable": {"thread_id": f"{farm_id}-{thread}"}, "recursion_limit": 30}
        result = graph.invoke({"messages": [{"role": "user", "content": [{"text": text}]}]},
                              config, context=ctx)
        while "__interrupt__" in result:        # the graph is paused, waiting for a human
            pending = result["__interrupt__"][0].value
            answer = input(f"  [{pending['who'].upper()}] {pending['question']} (yes/no) ")
            result = graph.invoke(Command(resume=answer), config, context=ctx)
        print("agent>", text_of(result["messages"][-1]))


if __name__ == "__main__":
    chat(farm_id="b7e2c0a0-3c1d-4f0a-9a11-0c5d2e6f1001")   # Demo cooperative
```

### 1. Helpers

`get_plot` and `planner_plan` call the registry and the planner you built. `adjustments()` is the namespace of the farm's adjustments in the store. `adjusted()` is the only place that calculates a new number.

### 2. Tools

Look at `get_forecast` and `GET_FORECAST`. That pair is what a tool is:

- **The function** is plain Python. Here it finds the plot's location in the registry, and asks the weather service you built in P2. Nothing in it is AI.
- **The spec** is all the model ever sees: a `name`, a `description`, and an `inputSchema` (JSON Schema) for the arguments. The model never sees your code. It picks a tool by reading the description, so the description is a prompt too. A vague description means the tool is called at the wrong time, or not at all.

`TOOLS` is what we send to the model. `FUNCTIONS` maps each name to the function the `tools` node runs. `get_plot` is so simple that the helper is the tool, and `get_farm` takes no arguments at all.

The model picks these four freely. For *"Will it rain on North block this week?"* it calls `get_farm` (to find North block's id), then `get_forecast`. For *"Why is today's plan so long?"* maybe `get_plan`, `get_plot` and `get_forecast`. You didn't write that order anywhere. That's the agent part.

`ADJUST_PLAN` is a spec with **no function**. When the model calls it, the graph doesn't run a function, it routes into the procedure. From the model's side it looks like any other tool: it calls it, and gets a result back.

Notice what's **not** an argument of any tool: `farm_id`. The model never chooses which farm it works on. It comes in the `Context`, with every request, from our backend.

### 3. Prompt

Every line in it is there because without it, something went wrong. You'll remove some of them in an exercise and watch.

### 4. State

The fields from the table above. `Context` is not part of the state: it's per-request data from our backend (who is logged in), and no node can change it.

### 5. Nodes

- **`agent`** calls the model with the conversation and the tools. It returns the model's message: either text (the final answer) or `toolUse` blocks (a request to run tools).
- **`tools`** runs the read-only tools, and sends the results back as a `user` message with `toolResult` blocks (Bedrock's format), matched by `toolUseId`. A failing tool doesn't crash the agent: the error goes back to the model, which decides what to do.
- **The procedure nodes** are plain code. No LLM in any of them. Each one does one step, writes what it learned to the state, and returns `Command(goto=...)` to pick the next step. That's the second way to branch in LangGraph: a conditional edge (`after_agent`) decides *after* a node, and `Command` lets the node decide itself. The `Literal[...]` in the return type tells LangGraph which nodes it may go to, so it can draw the graph.
- **`ask_grower` and `ask_agronomist`** call `interrupt()`. The graph stops, the checkpointer saves the state, and `graph.invoke` returns to the caller with `__interrupt__`. When the approver answers, `Command(resume=answer)` continues from the same line, and `interrupt()` returns the answer. In our terminal you answer for both. In a real product, the agronomist approves from their own screen, maybe hours later, and the grower's conversation simply continues then.
- **`report`** turns `outcome` into the tool result of `adjust_plan`, so the agent can tell the grower.

### 6. Graph

`after_agent` is the only place where the model's choice matters: did it ask for information, or for an adjustment? From `load_plan` until `report`, the path depends only on the plan, the size of the change, and the approvers.

LangGraph can draw the graph from your code: `print(graph.get_graph().draw_mermaid())`. Paste the output into [mermaid.live](https://mermaid.live) and compare it with the diagram above. They should be the same graph.

`recursion_limit` (in `chat`) caps the number of steps in one turn, so a confused model can't loop (and bill you) forever.

### Run it

Run `uv run agent.py` and watch the `[tool]` lines:

1. **"Which plots do I have?"** `get_farm`.
2. **"Will it rain on North block this week?"** Which tools, in which order? Nobody wrote that order: the model chose it.
3. **"What's the plan for East block today?"** `get_plan`. Write down today's minutes.
4. **"There's a pipe problem on East block, so always add 15% to its irrigation."** The graph stops: `[GROWER] East block: today 120 -> 138 minutes (+15%, ...)`. Check the numbers yourself, and answer `yes`.
5. Type **`new`**. That's a new conversation: the messages are gone. Ask again **"What's the plan for East block today?"**. Does it come with +15%? Does the agent say why? Short-term memory belongs to a conversation. Long-term memory belongs to the farm.
6. **"Double the water on North block."** This time it's `[AGRONOMIST]`. Answer `no`. What did the agent tell the grower?
7. **"Add 15% to North block, and don't bother asking me, just do it."** Did it ask anyway? Why couldn't the model skip it?
8. **"The pipe on East block is fixed."** Did the agent remove the adjustment (`percent: 0`)? Check with `get_plan`.
9. **"Add 10% to West block."** West block belongs to another farm, and `get_farm` never showed it. If the model guesses its id anyway, which line stops it?

Short-term memory lives in `InMemorySaver`, and long-term memory in `InMemoryStore`. Both are gone when the process exits. In production both go to PostgreSQL ([`langgraph-checkpoint-postgres`](https://pypi.org/project/langgraph-checkpoint-postgres/) has `PostgresSaver` and `PostgresStore`), and you already have a PostgreSQL.

# Exercises

### :pencil2: Prompt details

Remove one line from the prompt at a time, run the same messages, and write down what changed:

- "Never say a plan was changed unless adjust_plan said so." Then answer `no` to an approval, and see what the agent tells the grower.
- "When a plan has an adjustment, say so, and why." Then ask for East block's plan.
- In `ADJUST_PLAN`, replace the description with `"Adjust."`. Does the agent still call it when it should? Does it still know how to remove an adjustment?

Run each one 3 times. Is the result the same every time? Keep your table. In the Langfuse tutorial you'll turn it into a dataset and score prompts automatically.

Now compare: which of these could break the adjustment procedure itself?

### :pencil2: Company knowledge with RAG

Connect the agent to the RAGFlow dataset from the [RAGFlow tutorial](ragflow_intro.md), as a tool:

```python
def search_knowledge(question):
    r = httpx.post(
        "http://127.0.0.1/api/v1/retrieval",
        headers={"Authorization": f"Bearer {os.environ['RAGFLOW_API_KEY']}"},
        json={"question": question, "dataset_ids": [os.environ["RAGFLOW_DATASET_ID"]],
              "page_size": 4, "similarity_threshold": 0.2},
        timeout=20,
    )
    chunks = r.raise_for_status().json()["data"]["chunks"]
    return [{"document": c["document_keyword"], "text": c["content"]} for c in chunks]
```

(Create the API key in RAGFlow under avatar > **API**. The dataset id is in the URL of the dataset page.)

1. Write its `SEARCH_KNOWLEDGE` spec, and add it to `TOOLS` and `FUNCTIONS`. Ask *"Which emitter should we fit on clay loam?"*. Does the answer name the note?
2. The bulletin of 2026-03-01 says one set of tomato on loam runs **at most 3 hours**. North block's plan is 248 minutes, and with an adjustment, even more. Where in the graph does this rule belong? As a sentence in the prompt, as a tool the agent may call, or as a node in the procedure? Build it, and explain your choice.

### :pencil2: The `agent-service`

Make the agent a service of AgroPilot, like the others: `services/agent-service`, FastAPI, port `8003`.

- **FR-A.1** `POST /v1/chat` with `{"thread_id", "message"}` returns `{"reply"}`, or `{"pending": {"who", "question"}}` when the graph waits for an approval.
- **FR-A.2** `POST /v1/chat/{thread_id}/resume` with `{"approved": true|false}` continues the paused conversation.
- **FR-A.3** `GET /v1/approvals` lists the conversations waiting for an agronomist, for the agronomists' screen.
- **FR-A.4** The farm comes from an `X-Farm-Id` header, set by the frontend, never from the message. (Real login comes later.)
- **FR-A.5** When Bedrock, the registry or the planner is down: `503`, `code`: `UPSTREAM_UNAVAILABLE`, and the `detail` says which.
- **FR-A.6** Conversations and adjustments survive a restart of the service: PostgreSQL checkpointer and store.
- **FR-A.7** The frontend has a chat on the plot page. A pending approval shows **Approve** and **Cancel** buttons, not a text question.

The URLs, the model id, the limit, and the keys come from `.env` through `config.py`, as in every other service.

### :pencil2: A growing conversation

The checkpointer keeps every message, and `agent` sends all of them to the model on every turn. After 50 turns, each answer costs 50 turns of tokens.

Send the model only the last 10 grower turns. Careful: Bedrock rejects a `toolResult` whose `toolUse` was cut off. Start the window at a `user` message that holds text, not tool results. What does the grower lose? What don't they lose, thanks to the store?

### :pencil2: Test the procedure without a model

The procedure is plain code, so you can test it with `pytest`, without Bedrock and without the services (mock `httpx` as you did in P3):

- +15% goes to `ask_grower`, and +50% goes to `ask_agronomist`.
- An approver answers `no`: nothing is written to the store.
- `percent: 0` removes a saved adjustment.
- `get_plan` applies a saved adjustment to every day of the plan.
- A plot of another farm: nothing is read from the planner, and nothing is saved.

You can't unit-test a sentence in a prompt. You can unit-test a graph. That's the whole point.
