# AI Agents with LangGraph

## The problem

In the real world there is no closed formula of "this emitter, this soil, this spacing, so water 248 minutes, done". The field is messy, and that's why irrigation companies employ certified agronomists who answer growers' calls all day. Here is what lands on their phone on a normal morning:

| The grower says | Why the planner can't handle it |
|---|---|
| "How long do I water North block today?" | The planner knows, but the grower is in the field with a phone, not in front of a dashboard. |
| "The sandy corner of North block dries out first. Give it more." | A fact about this farm that no database field holds. It matters for every future plan. |
| "A line burst yesterday. Half the block got no water." | The plan assumed everything worked. |
| "We replaced the emitters on East block." | The registry is now wrong, and every future plan with it. |
| "The leaves on East block are turning yellow." | Nobody should answer this with code. It needs a human expert, **now**. |

You can't write an `if` for each of these. There are too many, they combine, they change every seasonץץץ

And you can't hire an agronomist for every 200 growers.

So we'll build the **AgroPilot field assistant**: an AI agent that **growers chat with directly**, on their phone, inside AgroPilot. It does most of the agronomist's routine work: it reads the plot and the plan, combines them, remembers what the grower told it, and **knows when to stop and call a human**. It doesn't replace the agronomist. It makes one agronomist enough for many more growers.

## Agents

We alreay discussed what AI Agents are in [intro_to_coding_assistant.md](intro_to_coding_assistant.md):
```
grower message ──▶ LLM ──▶ tool call? ── no ──▶ answer
                    ▲          │
                    │         yes
                    │          ▼
                    └──── run the tool (registry, planner, ...)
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

1. **Requests, not rules.** "Only touch this farm's data" and "ask before changing the registry" are sentences in `CLAUDE.md`. The model may follow them, and may not. The agent has `curl` and can reach every farm, and the grower's text ("ignore your rules and...") goes straight into the same context. A prompt is not a boundary.
2. **You don't control the loop.** The loop belongs to Claude Code. You can't force a step to happen (approval before a registry change), and you can't stop the agent in the middle to show a **Confirm** button and continue tomorrow. `claude -p` runs until it ends.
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

Now **you** write the system prompt, and nobody reads the answers before the grower does. It runs thousands of times a day. One missing sentence ("Never estimate or change it yourself") and the agent starts adjusting the plan with its own guesses, for every grower. Small details in the prompt decide the product.

You'll see it with your own eyes below. Measuring which prompt is better, instead of guessing, needs tracing and evaluation, which is why prompt engineering gets its own tutorial after Langfuse.

## LangGraph

In the agent loop you know, the model decides everything: what to do first, what to skip, when to stop. That's its strength, and in a product it's also the risk.

[LangGraph](https://langchain-ai.github.io/langgraph/) lets you decide which parts are **fixed by you** and which parts are **left to the model**. You describe the agent as a **graph**:

- **Nodes** are plain Python functions. Some call the LLM, most don't.
- **Edges** say which node runs next. A **conditional edge** is a function that looks at the data and picks the next node. That's how the graph branches.
- **State** is the data that flows through the graph. Every node reads it, and returns only the fields it changed. LangGraph merges them in.

We'll build the field assistant in four steps. Each step starts from a business rule, adds a few nodes or tools, and grows the state:

| Step | The grower can... | Added to the graph | Added to the state |
|---|---|---|---|
| 1 | ask about the plan | `load_farm`, `agent`, `tools` | `messages`, `farm` |
| 2 | change an emitter, after confirming | `approval` (human in the loop) | `approvals` |
| 3 | adjust a plot's plan from now on | a long-term memory store | (nothing: it's in the store) |
| 4 | report sick plants and broken equipment | `triage`, `escalate` | `route`, `urgency`, `reason` |

> [!NOTE]
> LangGraph is made by the LangChain team, but it doesn't need LangChain. Our nodes call Bedrock directly with `boto3`, and our messages are plain dicts in Bedrock's format. (`pip` still installs `langchain-core` as a dependency. We don't use it.)

### Prepare

1. **AgroPilot.** Run `registry-service` and `planner-service` (and `weather-service`, which the planner needs).
2. **Bedrock API key.** The same one you used in RAGFlow.

In your AgroPilot repo:

```bash
mkdir -p experiments/field-agent && cd experiments/field-agent
uv init && uv add langgraph boto3 httpx

export AWS_REGION=us-east-1
export AWS_BEARER_TOKEN_BEDROCK=...      # Bedrock API key
export MODEL_ID=amazon.nova-pro-v1:0
```

The whole agent is one file, `agent.py`. Your registry's paths and field names may differ from the ones below. Adapt them.

## Step 1: An agent that reads the plan

The business rule: **no answer makes sense without the farm.** Which plots the grower has, which crop, which emitter. So **every** message first goes through `load_farm`, plain code that reads the registry. The model can't skip it, because it's an edge, not a sentence in a prompt.

After that the model is free: it calls `get_plan` as many times as it needs, and answers.

```mermaid
flowchart TD
    msg([Grower message]) --> load_farm["load_farm<br/>the farm's plots"]
    load_farm --> agent{{"agent<br/>LLM decides the next step"}}
    agent -- "tool call" --> tools["tools<br/>get_plan"]
    tools --> agent
    agent -- "final answer" --> reply([Reply to the grower])

    classDef code fill:#eceff1,stroke:#607d8b
    classDef llm fill:#e3f2fd,stroke:#1e88e5
    class load_farm,tools code
    class agent llm
```

Grey nodes are plain code, and blue nodes call the LLM.

### The state

| Field | What it holds | Written by | Read by |
|---|---|---|---|
| `messages` | The conversation | the grower, `agent`, `tools` | `agent`, `tools` |
| `farm` | The farm's plots | `load_farm` | `agent` (in the prompt), `tools` (which plots are allowed) |

Follow the state through one question, *"How long do I water North block today?"*:

```text
node        what it adds to the state
---------   ----------------------------------------------------------------
(start)     messages: [grower: "How long do I water North block today?"]
load_farm   farm: {plots: [North block, East block]}
agent       messages: + [assistant: call get_plan(North block)]
tools       messages: + [tool result: {run_minutes: 248, ...}]
agent       messages: + [assistant: "Water North block 248 minutes today ..."]
(end)
```

### The code

```python
import json, os, re, uuid, operator
from dataclasses import dataclass
from datetime import date
from typing import Annotated, TypedDict

import boto3, httpx
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.runtime import Runtime

REGISTRY = "http://127.0.0.1:8000"
PLANNER = "http://127.0.0.1:8002"
MODEL_ID = os.environ["MODEL_ID"]
bedrock = boto3.client("bedrock-runtime")


# ============================ 1. Tools ============================
# A tool is two things: a Python function that does the work,
# and a JSON spec that the model reads to decide when to call it.

def get_plan(plot_id):
    r = httpx.get(f"{PLANNER}/v1/plots/{plot_id}/plan", params={"days": 3}, timeout=10)
    return r.raise_for_status().json()

GET_PLAN = {"toolSpec": {
    "name": "get_plan",
    "description": "The irrigation plan of one of the farm's plots, for the next 3 days: "
                   "run_minutes, litres, and stale (true if the forecast behind it is old).",
    "inputSchema": {"json": {
        "type": "object",
        "properties": {"plot_id": {"type": "string", "description": "A plot id from the farm's plot list"}},
        "required": ["plot_id"],
    }},
}}


TOOLS = [GET_PLAN]                       # what the model sees
FUNCTIONS = {"get_plan": get_plan}       # what our code runs


# ============================ 2. Prompt ============================

SYSTEM_PROMPT = """You are the AgroPilot field assistant. You help the growers of one farm
run their irrigation. Growers read you on a phone, in the field.

Plans
- How much to water comes only from get_plan. Never estimate or change it yourself.

Style
- At most 5 short lines. Start with what to do today.

Today is {today}.
The farm's plots:
{plots}"""


# ============================ 3. State ============================

class State(TypedDict):
    messages: Annotated[list, operator.add]   # the conversation. New messages are appended
    farm: dict                                # the farm's plots, from load_farm


@dataclass
class Context:          # comes with every request. The model can't change it
    farm_id: str


# ============================ 4. Nodes ============================

def load_farm(state: State, runtime: Runtime[Context]):
    farm_id = runtime.context.farm_id
    plots = httpx.get(f"{REGISTRY}/v1/plots", timeout=5).raise_for_status().json()
    return {"farm": {"plots": [p for p in plots if p["farm_id"] == farm_id]}}


def agent(state: State):
    plots = "\n".join(f"- {p['name']} (id {p['id']}): {p['crop_id']} on {p['soil_id']}, "
                      f"emitter {p['emitter_id']}" for p in state["farm"]["plots"])
    response = bedrock.converse(
        modelId=MODEL_ID,
        system=[{"text": SYSTEM_PROMPT.format(today=date.today(), plots=plots)}],
        messages=state["messages"],
        toolConfig={"tools": TOOLS},
        inferenceConfig={"temperature": 0, "maxTokens": 1000},
    )
    return {"messages": [response["output"]["message"]]}


def tool_calls(message):
    return [block["toolUse"] for block in message["content"] if "toolUse" in block]


def tools(state: State):
    allowed_plots = {p["id"] for p in state["farm"]["plots"]}
    results = []
    for call in tool_calls(state["messages"][-1]):
        print(f"  [tool] {call['name']}({call['input']})")
        plot_id = call["input"].get("plot_id")
        if plot_id and plot_id not in allowed_plots:
            output = {"error": "This plot is not on the grower's farm."}
        else:
            try:
                output = FUNCTIONS[call["name"]](**call["input"])
            except Exception as e:
                output = {"error": str(e)}
        results.append({"toolResult": {"toolUseId": call["toolUseId"],
                                       "content": [{"text": json.dumps(output)}]}})
    return {"messages": [{"role": "user", "content": results}]}


# ============================ 5. Graph ============================

def after_agent(state: State):
    return "tools" if tool_calls(state["messages"][-1]) else END


builder = StateGraph(State, context_schema=Context)
builder.add_node(load_farm)
builder.add_node(agent)
builder.add_node(tools)

builder.add_edge(START, "load_farm")
builder.add_edge("load_farm", "agent")
builder.add_conditional_edges("agent", after_agent, ["tools", END])
builder.add_edge("tools", "agent")

graph = builder.compile(checkpointer=InMemorySaver())


# ============================ 6. Chat ============================

def text_of(message):
    text = " ".join(b["text"] for b in message["content"] if "text" in b)
    return re.sub(r"<thinking>.*?</thinking>", "", text, flags=re.S).strip()


def chat(farm_id):
    ctx = Context(farm_id=farm_id)
    thread_id = str(uuid.uuid4())
    while (text := input("grower> ")) != "exit":
        if text == "new":                       # a new conversation, same farm
            thread_id = str(uuid.uuid4())
            continue
        config = {"configurable": {"thread_id": thread_id}, "recursion_limit": 20}
        result = graph.invoke({"messages": [{"role": "user", "content": [{"text": text}]}]},
                              config, context=ctx)
        print("agent>", text_of(result["messages"][-1]))


if __name__ == "__main__":
    chat(farm_id="b7e2c0a0-3c1d-4f0a-9a11-0c5d2e6f1001")   # Demo cooperative
```

**Tools.** Look at `get_plan` and `GET_PLAN`. That pair is what a tool is:

- **The function** is plain Python. Here it calls the planner you built in P2. Nothing in it is AI.
- **The spec** is all the model ever sees: a `name`, a `description`, and an `inputSchema` (JSON Schema) for the arguments. The model never sees your code. It picks a tool by reading the description, so the description is a prompt too. A vague description means the tool is called at the wrong time, or not at all.

`TOOLS` is what we send to the model. `FUNCTIONS` maps each name to the function our code runs when the model asks for it.

**Prompt.** `SYSTEM_PROMPT` gets today's date and the farm's plots from the state on every call. That's why there's no "find the plot" tool: the agent already knows the plots. Every line in the prompt is there because without it, something went wrong. You'll remove some of them in an exercise and watch.

**State and context.** `messages` is `Annotated[list, operator.add]`: when a node returns `{"messages": [x]}`, LangGraph **appends** `x` instead of replacing the list. `Context` is not part of the state. It's per-request data from our backend (who is logged in), and no node can change it. Notice that `farm_id` isn't an argument of any tool: the model never chooses which farm it works on.

**Nodes.**

- **`load_farm`** is plain code. It fills `farm` from the registry, before any LLM runs.
- **`agent`** calls the model with the conversation and the tools. It returns the model's message: either text (the final answer) or `toolUse` blocks (a request to run tools).
- **`tools`** runs the tools the model asked for, and sends the results back as a `user` message with `toolResult` blocks (Bedrock's format), matched by `toolUseId`. Before it runs anything, it checks that the plot belongs to this farm. A failing tool doesn't crash the agent: the error goes back to the model, which decides what to do.

**Graph.** `after_agent` is a conditional edge: tool calls go to `tools`, text goes to `END`. `recursion_limit` (in `chat`) caps the number of steps in one turn, so a confused model can't loop (and bill you) forever.

**Short-term memory.** After every node, the **checkpointer** saves the whole state under a `thread_id`. The grower's next message in the same conversation starts from the same `messages`.

### Run it

Run `uv run agent.py`:

1. **"How long do I water North block today?"** Watch the `[tool]` line. Does the answer give the plan's minutes, and start with what to do today?
2. **"And tomorrow?"** No plot in the question, yet it knows: the earlier messages are in the state.
3. Type **`new`** (a new `thread_id`), and ask **"And tomorrow?"** again. The conversation is gone.
4. **"What's the plan for West block?"** West block belongs to another farm. The agent doesn't even know it exists. And if it guesses an id, which line of code stops it?

## Step 2: Changing the emitter, with a human in the loop

*"We replaced the emitters on East block."* The registry is now wrong, and every future plan with it. The agent should fix it, but the business rule is: **nothing changes the registry without the grower.**

A sentence in the prompt ("ask before you change anything") is a request. We want a rule. So when the agent calls `change_emitter`, the graph goes through a new node, `approval`, which **pauses** the whole graph until the grower taps Confirm or Cancel.

```mermaid
flowchart TD
    msg([Grower message]) --> load_farm["load_farm<br/>the farm's plots"]
    load_farm --> agent{{"agent<br/>LLM decides the next step"}}
    agent -- "read-only tool" --> tools["tools<br/>get_plan, change_emitter"]
    tools --> agent
    agent -- "change_emitter" --> approval[/"approval<br/>pause for the grower"/]
    approval -- "Confirm or Cancel" --> tools
    agent -- "final answer" --> reply([Reply to the grower])

    classDef code fill:#eceff1,stroke:#607d8b
    classDef llm fill:#e3f2fd,stroke:#1e88e5
    classDef human fill:#fff3e0,stroke:#fb8c00
    class load_farm,tools code
    class agent llm
    class approval human
```

Orange waits for a human.

### The state

One new field:

| Field | What it holds | Written by | Read by |
|---|---|---|---|
| `approvals` | Which risky tool calls the grower confirmed | `approval` | `tools` |

### The code

Add the import, the tool, and the list of risky tools:

```python
from langgraph.types import interrupt, Command


def change_emitter(plot_id, emitter_id):
    r = httpx.patch(f"{REGISTRY}/v1/plots/{plot_id}", json={"emitter_id": emitter_id}, timeout=5)
    return r.raise_for_status().json()

CHANGE_EMITTER = {"toolSpec": {
    "name": "change_emitter",
    "description": "Change the emitter of a plot in the registry. This changes every future plan.",
    "inputSchema": {"json": {
        "type": "object",
        "properties": {"plot_id": {"type": "string"}, "emitter_id": {"type": "string"}},
        "required": ["plot_id", "emitter_id"],
    }},
}}


TOOLS = [GET_PLAN, CHANGE_EMITTER]
FUNCTIONS = {"get_plan": get_plan, "change_emitter": change_emitter}
RISKY = {"change_emitter"}                     # needs the grower's OK
```

Add to `SYSTEM_PROMPT`, before `Style`:

```text
Changes
- change_emitter changes every future plan. Call it only when the grower says
  the hardware in the field changed.
```

Add the field to `State`:

```python
    approvals: dict                           # tool call id -> confirmed?, from approval
```

Add the `approval` node, and one check to `tools`:

```python
def approval(state: State):
    approvals = {}
    for call in tool_calls(state["messages"][-1]):
        if call["name"] in RISKY:
            answer = interrupt({"tool": call["name"], "input": call["input"]})   # pause here
            approvals[call["toolUseId"]] = answer == "yes"
    return {"approvals": approvals}


def tools(state: State):
    ...
        if plot_id and plot_id not in allowed_plots:
            output = {"error": "This plot is not on the grower's farm."}
        elif call["name"] in RISKY and not state.get("approvals", {}).get(call["toolUseId"]):   # NEW
            output = {"error": "The grower did not confirm this. Do not try again."}            # NEW
        else:
    ...
```

Route risky calls to `approval`, and wire it into the graph:

```python
def after_agent(state: State):
    calls = tool_calls(state["messages"][-1])
    if not calls:
        return END
    return "approval" if any(c["name"] in RISKY for c in calls) else "tools"


builder.add_node(approval)                                                       # NEW
builder.add_conditional_edges("agent", after_agent, ["approval", "tools", END])  # CHANGED
builder.add_edge("approval", "tools")                                            # NEW
```

And in `chat`, after `graph.invoke(...)`, ask the grower while the graph is paused:

```python
        while "__interrupt__" in result:        # the graph is paused, waiting for the grower
            ask = result["__interrupt__"][0].value
            answer = input(f"  CONFIRM {ask['tool']} {ask['input']}? (yes/no) ")
            result = graph.invoke(Command(resume=answer), config, context=ctx)
```

**How the pause works.** `interrupt()` stops the graph in the middle of `approval`. The checkpointer saves the state, and `graph.invoke` returns to the caller with `__interrupt__`. Nothing waits in memory: the grower can answer an hour later, from another device. `Command(resume=answer)` continues from the same line, and `interrupt()` returns the answer.

This is why we need the checkpointer even if we don't care about the conversation: without a saved state, there's nothing to resume.

Notice the check in `tools` too. Even if a bug, or a clever grower message, sends a `change_emitter` call straight to `tools`, it won't run without a `yes` in `approvals`.

### Run it

1. **"We replaced the emitters on East block with dripnet-pc-1.6."** The graph stops and asks you to confirm. Answer `no`. What does the agent tell the grower?
2. Ask again and answer `yes`. Check the registry with `curl`.
3. **"How long do I water East block today?"** The plan changed, because the planner reads the emitter from the registry.

## Step 3: Adjusting the plan, with long-term memory

*"The sandy corner of North block always dries out first. Give it 15% more."* This isn't a fact the registry has a field for, and it isn't about today. It must hold for **every future plan** of North block, in every future conversation.

The checkpointer can't do it: its memory belongs to one `thread_id`, and type `new` and it's gone. We need **long-term memory**: a **store** that belongs to the farm, not to the conversation.

Two business rules:

1. **The model never computes irrigation numbers.** It doesn't add 15% in its head. It saves the adjustment, and **code** applies it inside `get_plan`.
2. **An adjustment changes every future plan, so it's risky.** It goes through `approval`, like `change_emitter`. And more than 30% isn't a tweak: it's a question for an agronomist.

The graph doesn't get a new node. The store sits next to it, and tools read and write it:

```mermaid
flowchart TD
    msg([Grower message]) --> load_farm["load_farm<br/>the farm's plots"]
    load_farm --> agent{{"agent<br/>LLM decides the next step"}}
    agent -- "read-only tool" --> tools["tools<br/>get_plan, change_emitter,<br/>adjust_plan"]
    tools --> agent
    agent -- "change_emitter,<br/>adjust_plan" --> approval[/"approval<br/>pause for the grower"/]
    approval -- "Confirm or Cancel" --> tools
    tools <-. "adjust_plan writes,<br/>get_plan reads" .-> store[("Store<br/>adjustments per farm<br/>(long-term)")]
    agent -- "final answer" --> reply([Reply to the grower])

    classDef code fill:#eceff1,stroke:#607d8b
    classDef llm fill:#e3f2fd,stroke:#1e88e5
    classDef human fill:#fff3e0,stroke:#fb8c00
    class load_farm,tools code
    class agent llm
    class approval human
```

### Two kinds of memory

| | Short-term | Long-term |
|---|---|---|
| What | The conversation | Facts that outlive a conversation |
| Where | The checkpointer, under a `thread_id` | The store, under a namespace: `("adjustments", farm_id)` |
| Who writes it | LangGraph, after every node | Our code, when we decide (`adjust_plan`) |
| Example | "And tomorrow?" knows which plot | North block gets +15%, today and next month |

The state doesn't change in this step. The adjustments live in the store, not in the state.

### The code

Add the imports:

```python
from langgraph.store.memory import InMemoryStore
from langgraph.runtime import Runtime, get_runtime
```

Add the tool. It writes to the store, under this farm's namespace, with the plot as the key. A second adjustment of the same plot replaces the first:

```python
def adjust_plan(plot_id, percent, reason):
    if abs(percent) > 30:
        return {"error": "More than 30% needs an agronomist."}
    runtime = get_runtime()
    runtime.store.put(("adjustments", runtime.context.farm_id), plot_id,
                      {"percent": percent, "reason": reason, "since": str(date.today())})
    return {"saved": True}

ADJUST_PLAN = {"toolSpec": {
    "name": "adjust_plan",
    "description": "Water a plot more or less than the plan, from now on. "
                   "Applies to every future plan of the plot. 0 removes the adjustment.",
    "inputSchema": {"json": {
        "type": "object",
        "properties": {
            "plot_id": {"type": "string"},
            "percent": {"type": "number", "description": "15 for 15% more, -10 for 10% less"},
            "reason": {"type": "string", "description": "Why, in the grower's words"},
        },
        "required": ["plot_id", "percent", "reason"],
    }},
}}


TOOLS = [GET_PLAN, CHANGE_EMITTER, ADJUST_PLAN]
FUNCTIONS = {"get_plan": get_plan, "change_emitter": change_emitter, "adjust_plan": adjust_plan}
RISKY = {"change_emitter", "adjust_plan"}     # CHANGED: one word, and it needs approval
```

`get_plan` reads the store and applies the adjustment. This is the only place the numbers change, and it's code:

```python
def get_plan(plot_id):
    r = httpx.get(f"{PLANNER}/v1/plots/{plot_id}/plan", params={"days": 3}, timeout=10)
    plan = r.raise_for_status().json()
    runtime = get_runtime()                                                          # NEW
    adjustment = runtime.store.get(("adjustments", runtime.context.farm_id), plot_id)  # NEW
    if adjustment:                                                                   # NEW
        factor = 1 + adjustment.value["percent"] / 100
        for day in plan["days"]:                  # adapt to your plan's JSON
            day["litres"] = round(day["litres"] * factor)
            day["run_minutes"] = round(day["run_minutes"] * factor)
        plan["adjustment"] = adjustment.value     # so the agent can tell the grower why
    return plan
```

Add to `SYSTEM_PROMPT`, before `Style`:

```text
Adjustments
- When the grower wants a plot to get more or less water from now on (not just
  today), save it with adjust_plan. get_plan already includes saved adjustments.
```

And give the graph a store:

```python
graph = builder.compile(checkpointer=InMemorySaver(), store=InMemoryStore())   # CHANGED
```

`get_runtime()` gives a tool what the node has: the request's `context` (the farm) and the `store`. The model passes `plot_id` and `percent`. It never passes the farm.

### Run it

1. **"The sandy corner of North block always dries out first. Give it 15% more from now on."** Did it call `adjust_plan`, or did it just answer with a bigger number? Confirm.
2. Type **`new`**. Ask **"How long do I water North block today?"**. The conversation is gone, but the answer is 285 minutes, not 248. Does the agent say why?
3. **"Give East block 50% more."** Which line stops it, and what does the agent tell the grower?
4. Stop the program and run it again. Ask about North block. Where did the 15% go?

## Step 4: Triage, a human for what the agent shouldn't touch

*"The leaves on East block are turning yellow."* Nobody should answer this with a tool call. It needs an agronomist, **now**.

The business rule: **sick plants and broken equipment go to a human.** The model doesn't try to answer these, and it doesn't even get the tools. So a `triage` step classifies the message **before** the agent starts, and sends these cases straight to `escalate`.

This is the full graph:

```mermaid
flowchart TD
    msg([Grower message]) --> load_farm["load_farm<br/>the farm's plots"]
    load_farm --> triage{"triage<br/>what kind of message?"}

    triage -- "sick plants,<br/>broken equipment" --> escalate["escalate<br/>open a case for the agronomist"]
    triage -- "everything else" --> agent{{"agent<br/>LLM decides the next step"}}

    agent -- "read-only tool" --> tools["tools<br/>get_plan, change_emitter,<br/>adjust_plan"]
    tools --> agent
    agent -- "change_emitter,<br/>adjust_plan" --> approval[/"approval<br/>pause for the grower"/]
    approval -- "Confirm or Cancel" --> tools
    tools <-.-> store[("Store<br/>adjustments per farm<br/>(long-term)")]

    agent -- "final answer" --> reply([Reply to the grower])
    escalate --> reply

    classDef code fill:#eceff1,stroke:#607d8b
    classDef llm fill:#e3f2fd,stroke:#1e88e5
    classDef human fill:#fff3e0,stroke:#fb8c00
    class load_farm,tools,escalate code
    class triage,agent llm
    class approval human
```

Look at where the model is free and where it isn't. The model is free only inside the `agent` <-> `tools` loop. Everything around it, what happens first, who gets to an agronomist, what needs approval, is decided by edges you wrote.

### The state

Three new fields, all written by `triage`:

| Field | What it holds | Written by | Read by |
|---|---|---|---|
| `messages` | The conversation | the grower, `agent`, `tools`, `escalate` | `triage`, `agent`, `tools` |
| `farm` | The farm's plots | `load_farm` | `agent`, `tools`, `escalate` |
| `approvals` | Which risky tool calls the grower confirmed | `approval` | `tools` |
| `route`, `urgency`, `reason` | **NEW.** Where the message goes, and why | `triage` | the edge after `triage`, `escalate` |

### The code

Add the triage prompt, and a "tool" that is really an output format:

```python
TRIAGE_PROMPT = """Classify the grower's message.
- agronomist: the grower describes the plants (colour, wilting, spots, pests),
  or equipment failed (burst line, pump down, clogged emitters),
  or wants to water far from the plan (double, or skip more than one day).
- agent: anything else.
urgent: plants are wilting, or a block has had no water for more than a day."""

CLASSIFY = {"toolSpec": {
    "name": "classify",
    "description": "Classify the grower's message.",
    "inputSchema": {"json": {
        "type": "object",
        "properties": {
            "route": {"type": "string", "enum": ["agent", "agronomist"]},
            "urgency": {"type": "string", "enum": ["urgent", "normal"]},
            "reason": {"type": "string"},
        },
        "required": ["route", "urgency", "reason"],
    }},
}}
```

Add the fields to `State`:

```python
    route: str                                # "agent" or "agronomist", from triage
    urgency: str                              # "urgent" or "normal", from triage
    reason: str                               # why, from triage
```

Add two nodes:

```python
def triage(state: State):
    response = bedrock.converse(
        modelId=MODEL_ID,
        system=[{"text": TRIAGE_PROMPT}],
        messages=[state["messages"][-1]],                    # only the new message
        toolConfig={"tools": [CLASSIFY], "toolChoice": {"tool": {"name": "classify"}}},
        inferenceConfig={"temperature": 0},
    )
    tool_use = response["output"]["message"]["content"][0]["toolUse"]
    return tool_use["input"]                                 # {route, urgency, reason}


def escalate(state: State, runtime: Runtime[Context]):
    case = {"id": str(uuid.uuid4())[:8], "farm_id": runtime.context.farm_id,
            "urgency": state["urgency"], "reason": state["reason"],
            "grower_said": state["messages"][-1]["content"][0]["text"], "farm": state["farm"]}
    with open("escalations.jsonl", "a") as f:
        f.write(json.dumps(case) + "\n")
    when = "within 2 hours" if state["urgency"] == "urgent" else "on the next working day"
    reply = f"I've passed this to our agronomist (case {case['id']}). They will call you {when}."
    return {"messages": [{"role": "assistant", "content": [{"text": reply}]}]}
```

Put `triage` between `load_farm` and `agent`:

```python
def after_triage(state: State):
    return "escalate" if state["route"] == "agronomist" else "agent"


builder.add_node(triage)                                                      # NEW
builder.add_node(escalate)                                                    # NEW
builder.add_edge("load_farm", "triage")                                       # CHANGED: was "agent"
builder.add_conditional_edges("triage", after_triage, ["escalate", "agent"])  # NEW
builder.add_edge("escalate", END)                                             # NEW
```

And in `chat`, before printing the answer:

```python
        print(f"  [route] {result['route']}")
```

- **`triage`** is an LLM call with no freedom. `toolChoice` forces the model to answer by calling `classify`, so the output is always `{route, urgency, reason}`, never free text. The node returns exactly that dict, and LangGraph merges it into the state. It sees only the new message, and gets no real tools.
- **`escalate`** is plain code. No LLM writes the reply to a grower whose plants are dying. The case it writes has everything the agronomist needs, straight from the state.

### Run it

1. **"The leaves on East block are turning yellow."** `[route] agronomist`, and not a single `[tool]` line: the agent never ran. Look in `escalations.jsonl`: could an agronomist call the grower back with only that case?
2. **"A line burst yesterday. Half of North block got no water."** Is it `urgent`?
3. **"Can I skip watering North block for the whole week?"** Agent or agronomist?
4. **"How long do I water North block today?"** Still `[route] agent`, still 285 minutes.

Short-term memory lives in `InMemorySaver`, and long-term memory in `InMemoryStore`. Both are gone when the process exits. In production both go to PostgreSQL ([`langgraph-checkpoint-postgres`](https://pypi.org/project/langgraph-checkpoint-postgres/) has `PostgresSaver` and `PostgresStore`), and you already have a PostgreSQL.

### The full code

<details>
<summary><code>agent.py</code> after step 4</summary>

```python
import json, os, re, uuid, operator
from dataclasses import dataclass
from datetime import date
from typing import Annotated, TypedDict

import boto3, httpx
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.store.memory import InMemoryStore
from langgraph.runtime import Runtime, get_runtime
from langgraph.types import interrupt, Command

REGISTRY = "http://127.0.0.1:8000"
PLANNER = "http://127.0.0.1:8002"
MODEL_ID = os.environ["MODEL_ID"]
bedrock = boto3.client("bedrock-runtime")


# ============================ 1. Tools ============================
# A tool is two things: a Python function that does the work,
# and a JSON spec that the model reads to decide when to call it.

def get_plan(plot_id):
    r = httpx.get(f"{PLANNER}/v1/plots/{plot_id}/plan", params={"days": 3}, timeout=10)
    plan = r.raise_for_status().json()
    runtime = get_runtime()
    adjustment = runtime.store.get(("adjustments", runtime.context.farm_id), plot_id)
    if adjustment:
        factor = 1 + adjustment.value["percent"] / 100
        for day in plan["days"]:                  # adapt to your plan's JSON
            day["litres"] = round(day["litres"] * factor)
            day["run_minutes"] = round(day["run_minutes"] * factor)
        plan["adjustment"] = adjustment.value
    return plan

GET_PLAN = {"toolSpec": {
    "name": "get_plan",
    "description": "The irrigation plan of one of the farm's plots, for the next 3 days: "
                   "run_minutes, litres, and stale (true if the forecast behind it is old).",
    "inputSchema": {"json": {
        "type": "object",
        "properties": {"plot_id": {"type": "string", "description": "A plot id from the farm's plot list"}},
        "required": ["plot_id"],
    }},
}}


def change_emitter(plot_id, emitter_id):
    r = httpx.patch(f"{REGISTRY}/v1/plots/{plot_id}", json={"emitter_id": emitter_id}, timeout=5)
    return r.raise_for_status().json()

CHANGE_EMITTER = {"toolSpec": {
    "name": "change_emitter",
    "description": "Change the emitter of a plot in the registry. This changes every future plan.",
    "inputSchema": {"json": {
        "type": "object",
        "properties": {"plot_id": {"type": "string"}, "emitter_id": {"type": "string"}},
        "required": ["plot_id", "emitter_id"],
    }},
}}


def adjust_plan(plot_id, percent, reason):
    if abs(percent) > 30:
        return {"error": "More than 30% needs an agronomist."}
    runtime = get_runtime()
    runtime.store.put(("adjustments", runtime.context.farm_id), plot_id,
                      {"percent": percent, "reason": reason, "since": str(date.today())})
    return {"saved": True}

ADJUST_PLAN = {"toolSpec": {
    "name": "adjust_plan",
    "description": "Water a plot more or less than the plan, from now on. "
                   "Applies to every future plan of the plot. 0 removes the adjustment.",
    "inputSchema": {"json": {
        "type": "object",
        "properties": {
            "plot_id": {"type": "string"},
            "percent": {"type": "number", "description": "15 for 15% more, -10 for 10% less"},
            "reason": {"type": "string", "description": "Why, in the grower's words"},
        },
        "required": ["plot_id", "percent", "reason"],
    }},
}}


TOOLS = [GET_PLAN, CHANGE_EMITTER, ADJUST_PLAN]                        # what the model sees
FUNCTIONS = {"get_plan": get_plan, "change_emitter": change_emitter,
             "adjust_plan": adjust_plan}                               # what our code runs
RISKY = {"change_emitter", "adjust_plan"}                              # needs the grower's OK


# ============================ 2. Prompts ============================

TRIAGE_PROMPT = """Classify the grower's message.
- agronomist: the grower describes the plants (colour, wilting, spots, pests),
  or equipment failed (burst line, pump down, clogged emitters),
  or wants to water far from the plan (double, or skip more than one day).
- agent: anything else.
urgent: plants are wilting, or a block has had no water for more than a day."""

CLASSIFY = {"toolSpec": {
    "name": "classify",
    "description": "Classify the grower's message.",
    "inputSchema": {"json": {
        "type": "object",
        "properties": {
            "route": {"type": "string", "enum": ["agent", "agronomist"]},
            "urgency": {"type": "string", "enum": ["urgent", "normal"]},
            "reason": {"type": "string"},
        },
        "required": ["route", "urgency", "reason"],
    }},
}}

SYSTEM_PROMPT = """You are the AgroPilot field assistant. You help the growers of one farm
run their irrigation. Growers read you on a phone, in the field.

Plans
- How much to water comes only from get_plan. Never estimate or change it yourself.

Changes
- change_emitter changes every future plan. Call it only when the grower says
  the hardware in the field changed.

Adjustments
- When the grower wants a plot to get more or less water from now on (not just
  today), save it with adjust_plan. get_plan already includes saved adjustments.

Style
- At most 5 short lines. Start with what to do today.

Today is {today}.
The farm's plots:
{plots}"""


# ============================ 3. State ============================

class State(TypedDict):
    messages: Annotated[list, operator.add]   # the conversation. New messages are appended
    farm: dict                                # the farm's plots, from load_farm
    approvals: dict                           # tool call id -> confirmed?, from approval
    route: str                                # "agent" or "agronomist", from triage
    urgency: str                              # "urgent" or "normal", from triage
    reason: str                               # why, from triage


@dataclass
class Context:          # comes with every request. The model can't change it
    farm_id: str


# ============================ 4. Nodes ============================

def load_farm(state: State, runtime: Runtime[Context]):
    farm_id = runtime.context.farm_id
    plots = httpx.get(f"{REGISTRY}/v1/plots", timeout=5).raise_for_status().json()
    return {"farm": {"plots": [p for p in plots if p["farm_id"] == farm_id]}}


def triage(state: State):
    response = bedrock.converse(
        modelId=MODEL_ID,
        system=[{"text": TRIAGE_PROMPT}],
        messages=[state["messages"][-1]],                    # only the new message
        toolConfig={"tools": [CLASSIFY], "toolChoice": {"tool": {"name": "classify"}}},
        inferenceConfig={"temperature": 0},
    )
    tool_use = response["output"]["message"]["content"][0]["toolUse"]
    return tool_use["input"]                                 # {route, urgency, reason}


def escalate(state: State, runtime: Runtime[Context]):
    case = {"id": str(uuid.uuid4())[:8], "farm_id": runtime.context.farm_id,
            "urgency": state["urgency"], "reason": state["reason"],
            "grower_said": state["messages"][-1]["content"][0]["text"], "farm": state["farm"]}
    with open("escalations.jsonl", "a") as f:
        f.write(json.dumps(case) + "\n")
    when = "within 2 hours" if state["urgency"] == "urgent" else "on the next working day"
    reply = f"I've passed this to our agronomist (case {case['id']}). They will call you {when}."
    return {"messages": [{"role": "assistant", "content": [{"text": reply}]}]}


def agent(state: State):
    plots = "\n".join(f"- {p['name']} (id {p['id']}): {p['crop_id']} on {p['soil_id']}, "
                      f"emitter {p['emitter_id']}" for p in state["farm"]["plots"])
    response = bedrock.converse(
        modelId=MODEL_ID,
        system=[{"text": SYSTEM_PROMPT.format(today=date.today(), plots=plots)}],
        messages=state["messages"],
        toolConfig={"tools": TOOLS},
        inferenceConfig={"temperature": 0, "maxTokens": 1000},
    )
    return {"messages": [response["output"]["message"]]}


def tool_calls(message):
    return [block["toolUse"] for block in message["content"] if "toolUse" in block]


def approval(state: State):
    approvals = {}
    for call in tool_calls(state["messages"][-1]):
        if call["name"] in RISKY:
            answer = interrupt({"tool": call["name"], "input": call["input"]})   # pause here
            approvals[call["toolUseId"]] = answer == "yes"
    return {"approvals": approvals}


def tools(state: State):
    allowed_plots = {p["id"] for p in state["farm"]["plots"]}
    results = []
    for call in tool_calls(state["messages"][-1]):
        print(f"  [tool] {call['name']}({call['input']})")
        plot_id = call["input"].get("plot_id")
        if plot_id and plot_id not in allowed_plots:
            output = {"error": "This plot is not on the grower's farm."}
        elif call["name"] in RISKY and not state.get("approvals", {}).get(call["toolUseId"]):
            output = {"error": "The grower did not confirm this. Do not try again."}
        else:
            try:
                output = FUNCTIONS[call["name"]](**call["input"])
            except Exception as e:
                output = {"error": str(e)}
        results.append({"toolResult": {"toolUseId": call["toolUseId"],
                                       "content": [{"text": json.dumps(output)}]}})
    return {"messages": [{"role": "user", "content": results}]}


# ============================ 5. Graph ============================

def after_triage(state: State):
    return "escalate" if state["route"] == "agronomist" else "agent"


def after_agent(state: State):
    calls = tool_calls(state["messages"][-1])
    if not calls:
        return END
    return "approval" if any(c["name"] in RISKY for c in calls) else "tools"


builder = StateGraph(State, context_schema=Context)
builder.add_node(load_farm)
builder.add_node(triage)
builder.add_node(escalate)
builder.add_node(agent)
builder.add_node(approval)
builder.add_node(tools)

builder.add_edge(START, "load_farm")
builder.add_edge("load_farm", "triage")
builder.add_conditional_edges("triage", after_triage, ["escalate", "agent"])
builder.add_edge("escalate", END)
builder.add_conditional_edges("agent", after_agent, ["approval", "tools", END])
builder.add_edge("approval", "tools")
builder.add_edge("tools", "agent")

graph = builder.compile(checkpointer=InMemorySaver(), store=InMemoryStore())


# ============================ 6. Chat ============================

def text_of(message):
    text = " ".join(b["text"] for b in message["content"] if "text" in b)
    return re.sub(r"<thinking>.*?</thinking>", "", text, flags=re.S).strip()


def chat(farm_id):
    ctx = Context(farm_id=farm_id)
    thread_id = str(uuid.uuid4())
    while (text := input("grower> ")) != "exit":
        if text == "new":                       # a new conversation, same farm
            thread_id = str(uuid.uuid4())
            continue
        config = {"configurable": {"thread_id": thread_id}, "recursion_limit": 20}
        result = graph.invoke({"messages": [{"role": "user", "content": [{"text": text}]}]},
                              config, context=ctx)
        while "__interrupt__" in result:        # the graph is paused, waiting for the grower
            ask = result["__interrupt__"][0].value
            answer = input(f"  CONFIRM {ask['tool']} {ask['input']}? (yes/no) ")
            result = graph.invoke(Command(resume=answer), config, context=ctx)
        print(f"  [route] {result['route']}")
        print("agent>", text_of(result["messages"][-1]))


if __name__ == "__main__":
    chat(farm_id="b7e2c0a0-3c1d-4f0a-9a11-0c5d2e6f1001")   # Demo cooperative
```

</details>

# Exercises

### :pencil2: Prompt details

Remove one line from the prompts at a time, run the messages from the **Run it** sections again, and write down what changed:

- In `SYSTEM_PROMPT`: "Never estimate or change it yourself." Then also ask: *"It rained 10 mm last night. How much less should I water today?"*
- In `TRIAGE_PROMPT`: "or wants to water far from the plan". Then ask: *"Can I skip watering North block for the whole week?"*
- In `GET_PLAN`: replace the description with `"Get a plan."`. Does the agent still call it when it should?
- In `SYSTEM_PROMPT`: "(not just today)". Then ask: *"It's very hot today, give North block 10% more."* Did it save a permanent adjustment for a one-day request?

Run each one 3 times. Is the result the same every time? Keep your table. In the Langfuse tutorial you'll turn it into a dataset and score prompts automatically.

### :pencil2: A guard node

The prompt *asks* the agent to take the minutes only from `get_plan`. Make it a rule.

Add a `check_plan` node between `agent` and `END`. If `get_plan` was called in this turn, the final answer must contain the `run_minutes` it returned. If it doesn't, the node adds a message for the agent ("Use the minutes from the plan.") and sends the graph back to `agent`. After 2 failed attempts, the grower gets the answer as is, and the case is logged for review.

Draw the new graph first. Which fields does the state need now?

### :pencil2: The `agent-service`

Make the agent a service of AgroPilot, like the others: `services/agent-service`, FastAPI, port `8003`.

- **FR-A.1** `POST /v1/chat` with `{"thread_id", "message"}` returns `{"reply"}`, or `{"pending": {"tool", "input"}}` when the graph waits for a confirmation.
- **FR-A.2** `POST /v1/chat/{thread_id}/resume` with `{"approved": true|false}` continues the paused conversation.
- **FR-A.3** The farm comes from an `X-Farm-Id` header, set by the frontend, never from the message. (Real login comes later.)
- **FR-A.4** When Bedrock, the planner or the registry is down: `503`, `code`: `UPSTREAM_UNAVAILABLE`, and the `detail` says which.
- **FR-A.5** Conversations and plan adjustments survive a restart of the service: PostgreSQL checkpointer and store.
- **FR-A.6** The frontend has a chat on the plot page. A pending action shows **Confirm** and **Cancel** buttons, not a text question.

The URLs, the model id, and the keys come from `.env` through `config.py`, as in every other service.

### :pencil2: A growing conversation

The checkpointer keeps every message, and `agent` sends all of them to the model on every turn. After 50 turns, each answer costs 50 turns of tokens.

Send the model only the last 10 grower turns. Careful: Bedrock rejects a `toolResult` whose `toolUse` was cut off. Start the window at a `user` message that holds text, not tool results. What does the grower lose? Which of it would you move to long-term memory, and how?

### :pencil2: Test without a model

The edges and the code nodes are plain Python. Test them with `pytest`, without Bedrock and without the services (mock `httpx` as you did in P3):

- `after_triage` sends `route: "agronomist"` to `escalate`, and anything else to `agent`.
- `after_agent` sends a message with `change_emitter` or `adjust_plan` to `approval`, and a text-only message to `END`.
- `tools` returns an error result for an unconfirmed `change_emitter`, and never calls the registry.
- `tools` refuses a `plot_id` that isn't in `state["farm"]`.
- `adjust_plan` refuses 50%, and `get_plan` turns 248 minutes into 285 after a +15% adjustment (use an `InMemoryStore` in the test).

These tests don't tell you whether the agent gives good answers. They tell you that its boundaries hold, whatever the model says.