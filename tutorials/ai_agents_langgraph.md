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

We'll build the field assistant in four steps. Each step starts from a business rule, and grows the graph and the state:

| Step | The grower can... | Added to the graph | Added to the state |
|---|---|---|---|
| 1 | ask about the plan | `load_farm`, `agent`, `tools` | `messages`, `plots` |
| 2 | change an emitter, after confirming | `approval` (human in the loop) | `approved` |
| 3 | adjust a plot's plan from now on | long-term memory | (nothing) |
| 4 | report sick plants and broken equipment | `triage`, `escalate` | `route`, `urgency`, `reason` |

The code is for learning, not for production: no error handling, no timeouts, no login. The farm is a constant.

> [!NOTE]
> LangGraph is made by the LangChain team, but it doesn't need LangChain. Our nodes call Bedrock directly with `boto3`, and our messages are plain dicts in Bedrock's format. (`pip` still installs `langchain-core` as a dependency. We don't use it.)

## Step 1: An agent that reads the plan

In our agent, every message first goes through `load_farm`, plain code that reads the farm's plots from the registry. The model can't skip it, because it's an edge, not a sentence in a prompt.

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
| `plots` | The farm's plots | `load_farm` | `agent` (in the prompt), `tools` (which plots are allowed) |

Follow the state through one question, *"How long do I water North block today?"*:

```text
node        what it adds to the state
---------   ----------------------------------------------------------------
(start)     messages: [grower: "How long do I water North block today?"]
load_farm   plots: [North block, East block]
agent       messages: + [assistant: call get_plan(North block)]
tools       messages: + [tool result: {run_minutes: 248, ...}]
agent       messages: + [assistant: "Water North block 248 minutes today ..."]
(end)
```

### The code

```python
import operator
from typing import Annotated, TypedDict

import boto3, httpx
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver

REGISTRY = "http://127.0.0.1:8000"
PLANNER = "http://127.0.0.1:8002"
FARM_ID = "b7e2c0a0-3c1d-4f0a-9a11-0c5d2e6f1001"   # the grower's farm (Demo cooperative)
MODEL_ID = "amazon.nova-pro-v1:0"
bedrock = boto3.client("bedrock-runtime")


# ============================ Tools ============================

def get_plan(plot_id):
    return httpx.get(f"{PLANNER}/v1/plots/{plot_id}/plan", params={"days": 3}).json()


FUNCTIONS = {"get_plan": get_plan}       # what our code runs

TOOLS = [                                # what the model sees
    {"toolSpec": {
        "name": "get_plan",
        "description": "The irrigation plan of a plot for the next 3 days: run_minutes and litres per day.",
        "inputSchema": {"json": {
            "type": "object",
            "properties": {"plot_id": {"type": "string"}},
            "required": ["plot_id"],
        }},
    }},
]


# ============================ Prompt ============================

SYSTEM_PROMPT = """You are the AgroPilot field assistant. Growers read you on a phone, in the field.
- How much to water comes only from get_plan. Never estimate or change it yourself.
- At most 5 short lines.

The farm's plots:
{plots}"""


# ============================ State ============================

class State(TypedDict):
    messages: Annotated[list, operator.add]   # the conversation. New messages are appended
    plots: list                               # the farm's plots, from load_farm


# ============================ Nodes ============================

def load_farm(state: State):
    plots = httpx.get(f"{REGISTRY}/v1/plots").json()
    return {"plots": [p for p in plots if p["farm_id"] == FARM_ID]}


def agent(state: State):
    response = bedrock.converse(
        modelId=MODEL_ID,
        system=[{"text": SYSTEM_PROMPT.format(plots=state["plots"])}],
        messages=state["messages"],
        toolConfig={"tools": TOOLS},
    )
    return {"messages": [response["output"]["message"]]}


def tool_calls(message):
    return [block["toolUse"] for block in message["content"] if "toolUse" in block]


def tools(state: State):
    farm_plots = [p["id"] for p in state["plots"]]
    results = []
    for call in tool_calls(state["messages"][-1]):
        print(f"  [tool] {call['name']} {call['input']}")
        if call["input"]["plot_id"] not in farm_plots:
            output = {"error": "This plot is not on the grower's farm."}
        else:
            output = FUNCTIONS[call["name"]](**call["input"])
        results.append({"toolResult": {"toolUseId": call["toolUseId"], "content": [{"json": output}]}})
    return {"messages": [{"role": "user", "content": results}]}


# ============================ Graph ============================

def after_agent(state: State):
    return "tools" if tool_calls(state["messages"][-1]) else END


builder = StateGraph(State)
builder.add_node(load_farm)
builder.add_node(agent)
builder.add_node(tools)

builder.add_edge(START, "load_farm")
builder.add_edge("load_farm", "agent")
builder.add_conditional_edges("agent", after_agent, ["tools", END])
builder.add_edge("tools", "agent")

graph = builder.compile(checkpointer=InMemorySaver())


# ============================ Chat ============================

thread = 1
while (text := input("grower> ")) != "exit":
    if text == "new":                    # start a new conversation
        thread += 1
        continue
    config = {"configurable": {"thread_id": str(thread)}}
    result = graph.invoke({"messages": [{"role": "user", "content": [{"text": text}]}]}, config)
    print("agent>", result["messages"][-1]["content"][0]["text"])
```

**Tools.** A tool is two things:

- **A function** that our code runs. `get_plan` is plain Python that calls the planner you built in P2. Nothing in it is AI.
- **A JSON description** in `TOOLS`, which is all the model ever sees: a `name`, a `description`, and an `inputSchema` for the arguments. The model never sees your code. It picks a tool by reading the description, so the description is a prompt too.

The model answers with "call `get_plan` with `plot_id=...`". `FUNCTIONS` turns that name into the function we run.

**Prompt.** `SYSTEM_PROMPT` gets the farm's plots from the state on every call. That's why there's no "find the plot" tool: the agent already knows the plots.

**State.** `messages` is `Annotated[list, operator.add]`: when a node returns `{"messages": [x]}`, LangGraph **appends** `x` instead of replacing the list. Every other field is simply replaced.

**Nodes.**

- **`load_farm`** is plain code. It fills `plots`, before any LLM runs.
- **`agent`** calls the model with the conversation and the tools. The model answers with text (the final answer), or with `toolUse` blocks (a request to run tools).
- **`tools`** runs the requested tools, and sends the results back to the model as a `user` message with `toolResult` blocks. Before it runs anything, it checks that the plot belongs to this farm.

Notice that `FARM_ID` isn't an argument of any tool. The model never chooses which farm it works on.

**Graph.** `after_agent` is a conditional edge: tool calls go to `tools`, text goes to `END`.

**Short-term memory.** After every node, the **checkpointer** (`InMemorySaver`) saves the state under a `thread_id`. The grower's next message with the same `thread_id` continues from the same `messages`.

This agent have a conversation like:

1. "How long do I water North block today?"
2. "And tomorrow?" - No plot in the question, yet it knows: the earlier messages are in the state.

## Step 2: Changing the emitter, with a human in the loop

We want to tell the agent: *"We replaced the emitters on East block."*

But since it's a sensitive change, we want to **ask the grower to confirm** before we change the registry. 

A sentence in the prompt ("ask before you change anything") is a request. We want a rule. So when the agent calls the `change_emitter` tool, the graph goes through a new node, `approval`, which **pauses** the graph until the grower answers.

```mermaid
flowchart TD
    msg([Grower message]) --> load_farm["load_farm<br/>the farm's plots"]
    load_farm --> agent{{"agent<br/>LLM decides the next step"}}
    agent -- "get_plan" --> tools["tools<br/>get_plan, change_emitter"]
    tools --> agent
    agent -- "change_emitter" --> approval[/"approval<br/>pause for the grower"/]
    approval -- "yes or no" --> tools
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

| Field | What it holds | Written by | Read by |
|---|---|---|---|
| `approved` | **NEW.** Did the grower say yes? | `approval` | `tools` |

### The code

Lines that start with `+` are new, and lines with `-` were removed.

```diff
 import operator
 from typing import Annotated, TypedDict
 
 import boto3, httpx
 from langgraph.graph import StateGraph, START, END
 from langgraph.checkpoint.memory import InMemorySaver
+from langgraph.types import interrupt, Command
 
 REGISTRY = "http://127.0.0.1:8000"
 PLANNER = "http://127.0.0.1:8002"
 FARM_ID = "b7e2c0a0-3c1d-4f0a-9a11-0c5d2e6f1001"   # the grower's farm (Demo cooperative)
 MODEL_ID = "amazon.nova-pro-v1:0"
 bedrock = boto3.client("bedrock-runtime")
 
 
 # ============================ Tools ============================
 
 def get_plan(plot_id):
     return httpx.get(f"{PLANNER}/v1/plots/{plot_id}/plan", params={"days": 3}).json()
 
 
-FUNCTIONS = {"get_plan": get_plan}       # what our code runs
+def change_emitter(plot_id, emitter_id):
+    return httpx.patch(f"{REGISTRY}/v1/plots/{plot_id}", json={"emitter_id": emitter_id}).json()
 
-TOOLS = [                                # what the model sees
+
+FUNCTIONS = {"get_plan": get_plan, "change_emitter": change_emitter}   # what our code runs
+RISKY = {"change_emitter"}                                             # needs the grower's OK
+
+TOOLS = [                                                # what the model sees
     {"toolSpec": {
         "name": "get_plan",
         "description": "The irrigation plan of a plot for the next 3 days: run_minutes and litres per day.",
         "inputSchema": {"json": {
             "type": "object",
             "properties": {"plot_id": {"type": "string"}},
             "required": ["plot_id"],
         }},
     }},
+    {"toolSpec": {
+        "name": "change_emitter",
+        "description": "Change the emitter of a plot in the registry. This changes every future plan.",
+        "inputSchema": {"json": {
+            "type": "object",
+            "properties": {"plot_id": {"type": "string"}, "emitter_id": {"type": "string"}},
+            "required": ["plot_id", "emitter_id"],
+        }},
+    }},
 ]
 
 
 # ============================ Prompt ============================
 
 SYSTEM_PROMPT = """You are the AgroPilot field assistant. Growers read you on a phone, in the field.
 - How much to water comes only from get_plan. Never estimate or change it yourself.
+- Call change_emitter only when the grower says the hardware in the field changed.
 - At most 5 short lines.
 
 The farm's plots:
 {plots}"""
 
 
 # ============================ State ============================
 
 class State(TypedDict):
     messages: Annotated[list, operator.add]   # the conversation. New messages are appended
     plots: list                               # the farm's plots, from load_farm
+    approved: bool                            # did the grower confirm? from approval
 
 
 # ============================ Nodes ============================
 
 def load_farm(state: State):
     plots = httpx.get(f"{REGISTRY}/v1/plots").json()
     return {"plots": [p for p in plots if p["farm_id"] == FARM_ID]}
 
 
 def agent(state: State):
     response = bedrock.converse(
         modelId=MODEL_ID,
         system=[{"text": SYSTEM_PROMPT.format(plots=state["plots"])}],
         messages=state["messages"],
         toolConfig={"tools": TOOLS},
     )
     return {"messages": [response["output"]["message"]]}
 
 
 def tool_calls(message):
     return [block["toolUse"] for block in message["content"] if "toolUse" in block]
 
 
+def approval(state: State):
+    risky = [{c["name"]: c["input"]} for c in tool_calls(state["messages"][-1]) if c["name"] in RISKY]
+    answer = interrupt(risky)                # pause until the grower answers
+    return {"approved": answer == "yes"}
+
+
 def tools(state: State):
     farm_plots = [p["id"] for p in state["plots"]]
     results = []
     for call in tool_calls(state["messages"][-1]):
         print(f"  [tool] {call['name']} {call['input']}")
         if call["input"]["plot_id"] not in farm_plots:
             output = {"error": "This plot is not on the grower's farm."}
+        elif call["name"] in RISKY and not state["approved"]:
+            output = {"error": "The grower did not confirm. Do not try again."}
         else:
             output = FUNCTIONS[call["name"]](**call["input"])
         results.append({"toolResult": {"toolUseId": call["toolUseId"], "content": [{"json": output}]}})
     return {"messages": [{"role": "user", "content": results}]}
 
 
 # ============================ Graph ============================
 
 def after_agent(state: State):
-    return "tools" if tool_calls(state["messages"][-1]) else END
+    calls = tool_calls(state["messages"][-1])
+    if not calls:
+        return END
+    if any(c["name"] in RISKY for c in calls):
+        return "approval"
+    return "tools"
 
 
 builder = StateGraph(State)
 builder.add_node(load_farm)
 builder.add_node(agent)
+builder.add_node(approval)
 builder.add_node(tools)
 
 builder.add_edge(START, "load_farm")
 builder.add_edge("load_farm", "agent")
-builder.add_conditional_edges("agent", after_agent, ["tools", END])
+builder.add_conditional_edges("agent", after_agent, ["approval", "tools", END])
+builder.add_edge("approval", "tools")
 builder.add_edge("tools", "agent")
 
 graph = builder.compile(checkpointer=InMemorySaver())
 
 
 # ============================ Chat ============================
 
 thread = 1
 while (text := input("grower> ")) != "exit":
     if text == "new":                    # start a new conversation
         thread += 1
         continue
     config = {"configurable": {"thread_id": str(thread)}}
     result = graph.invoke({"messages": [{"role": "user", "content": [{"text": text}]}]}, config)
+    while "__interrupt__" in result:     # the graph is paused, waiting for the grower
+        answer = input(f"  CONFIRM {result['__interrupt__'][0].value}? (yes/no) ")
+        result = graph.invoke(Command(resume=answer), config)
     print("agent>", result["messages"][-1]["content"][0]["text"])
```

**How the pause works.** `interrupt()` stops the graph in the middle of `approval`. The checkpointer saves the state, and `graph.invoke` returns with `__interrupt__`. Nothing is left running: the grower can answer an hour later. `Command(resume=answer)` continues from the same line, and `interrupt()` returns the answer.

That's another job of the checkpointer: without a saved state, there's nothing to continue.

### Run it

1. **"We replaced the emitters on East block with dripnet-pc-1.6."** The graph stops and asks you to confirm. Answer `no`. What does the agent tell the grower?
2. Ask again and answer `yes`. Check the registry with `curl`.
3. **"How long do I water East block today?"** The plan changed, because the planner reads the emitter from the registry.

## Step 3: Adjusting the plan, with long-term memory

*"The sandy corner of North block always dries out first. Give it 15% more."* This isn't about today. It must hold for **every future plan** of North block, in every future conversation.

The checkpointer can't do it: its memory belongs to one `thread_id`. Type `new`, and it's gone. We need **long-term memory**: memory that belongs to the farm, not to the conversation.

Two business rules:

1. **The model never computes irrigation numbers.** It doesn't add 15% in its head. It saves the adjustment, and **code** applies it inside `get_plan`.
2. **An adjustment changes every future plan, so it's risky.** It goes through `approval`. And more than 30% isn't a tweak: it's a question for an agronomist.

The graph doesn't get a new node. The memory sits next to it:

```mermaid
flowchart TD
    msg([Grower message]) --> load_farm["load_farm<br/>the farm's plots"]
    load_farm --> agent{{"agent<br/>LLM decides the next step"}}
    agent -- "get_plan" --> tools["tools<br/>get_plan, change_emitter,<br/>adjust_plan"]
    tools --> agent
    agent -- "change_emitter,<br/>adjust_plan" --> approval[/"approval<br/>pause for the grower"/]
    approval -- "yes or no" --> tools
    tools <-. "adjust_plan writes,<br/>get_plan reads" .-> memory[("ADJUSTMENTS<br/>(long-term)")]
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
| Where | The checkpointer, per `thread_id` | `ADJUSTMENTS`, outside the graph |
| Who writes it | LangGraph, after every node | Our code, when we decide (`adjust_plan`) |
| Example | "And tomorrow?" knows which plot | North block gets +15%, today and next month |

The state doesn't change in this step: the adjustments aren't in the state.

### The code

Lines that start with `+` are new, and lines with `-` were removed.

```diff
 import operator
 from typing import Annotated, TypedDict
 
 import boto3, httpx
 from langgraph.graph import StateGraph, START, END
 from langgraph.checkpoint.memory import InMemorySaver
 from langgraph.types import interrupt, Command
 
 REGISTRY = "http://127.0.0.1:8000"
 PLANNER = "http://127.0.0.1:8002"
 FARM_ID = "b7e2c0a0-3c1d-4f0a-9a11-0c5d2e6f1001"   # the grower's farm (Demo cooperative)
 MODEL_ID = "amazon.nova-pro-v1:0"
 bedrock = boto3.client("bedrock-runtime")
 
 
 # ============================ Tools ============================
 
+ADJUSTMENTS = {}                         # plot_id -> percent. Long-term memory
+
 def get_plan(plot_id):
-    return httpx.get(f"{PLANNER}/v1/plots/{plot_id}/plan", params={"days": 3}).json()
+    plan = httpx.get(f"{PLANNER}/v1/plots/{plot_id}/plan", params={"days": 3}).json()
+    factor = 1 + ADJUSTMENTS.get(plot_id, 0) / 100
+    for day in plan["days"]:             # adapt to your plan's JSON
+        day["run_minutes"] = round(day["run_minutes"] * factor)
+        day["litres"] = round(day["litres"] * factor)
+    plan["adjustment_percent"] = ADJUSTMENTS.get(plot_id, 0)
+    return plan
 
 
 def change_emitter(plot_id, emitter_id):
     return httpx.patch(f"{REGISTRY}/v1/plots/{plot_id}", json={"emitter_id": emitter_id}).json()
 
 
-FUNCTIONS = {"get_plan": get_plan, "change_emitter": change_emitter}   # what our code runs
-RISKY = {"change_emitter"}                                             # needs the grower's OK
+def adjust_plan(plot_id, percent):
+    if abs(percent) > 30:
+        return {"error": "More than 30% needs an agronomist."}
+    ADJUSTMENTS[plot_id] = percent
+    return {"saved": True}
+
+
+FUNCTIONS = {"get_plan": get_plan, "change_emitter": change_emitter,
+             "adjust_plan": adjust_plan}                 # what our code runs
+RISKY = {"change_emitter", "adjust_plan"}                # needs the grower's OK
 
 TOOLS = [                                                # what the model sees
     {"toolSpec": {
         "name": "get_plan",
         "description": "The irrigation plan of a plot for the next 3 days: run_minutes and litres per day.",
         "inputSchema": {"json": {
             "type": "object",
             "properties": {"plot_id": {"type": "string"}},
             "required": ["plot_id"],
         }},
     }},
     {"toolSpec": {
         "name": "change_emitter",
         "description": "Change the emitter of a plot in the registry. This changes every future plan.",
         "inputSchema": {"json": {
             "type": "object",
             "properties": {"plot_id": {"type": "string"}, "emitter_id": {"type": "string"}},
             "required": ["plot_id", "emitter_id"],
         }},
     }},
+    {"toolSpec": {
+        "name": "adjust_plan",
+        "description": "Water a plot more or less than the plan, from now on. 0 removes the adjustment.",
+        "inputSchema": {"json": {
+            "type": "object",
+            "properties": {
+                "plot_id": {"type": "string"},
+                "percent": {"type": "number", "description": "15 for 15% more, -10 for 10% less"},
+            },
+            "required": ["plot_id", "percent"],
+        }},
+    }},
 ]
 
 
 # ============================ Prompt ============================
 
 SYSTEM_PROMPT = """You are the AgroPilot field assistant. Growers read you on a phone, in the field.
 - How much to water comes only from get_plan. Never estimate or change it yourself.
 - Call change_emitter only when the grower says the hardware in the field changed.
+- When the grower wants a plot to get more or less water from now on (not just today),
+  save it with adjust_plan. get_plan already includes saved adjustments.
 - At most 5 short lines.
 
 The farm's plots:
 {plots}"""
 
 
 # ============================ State ============================
 
 class State(TypedDict):
     messages: Annotated[list, operator.add]   # the conversation. New messages are appended
     plots: list                               # the farm's plots, from load_farm
     approved: bool                            # did the grower confirm? from approval
 
 
 # ============================ Nodes ============================
 
 def load_farm(state: State):
     plots = httpx.get(f"{REGISTRY}/v1/plots").json()
     return {"plots": [p for p in plots if p["farm_id"] == FARM_ID]}
 
 
 def agent(state: State):
     response = bedrock.converse(
         modelId=MODEL_ID,
         system=[{"text": SYSTEM_PROMPT.format(plots=state["plots"])}],
         messages=state["messages"],
         toolConfig={"tools": TOOLS},
     )
     return {"messages": [response["output"]["message"]]}
 
 
 def tool_calls(message):
     return [block["toolUse"] for block in message["content"] if "toolUse" in block]
 
 
 def approval(state: State):
     risky = [{c["name"]: c["input"]} for c in tool_calls(state["messages"][-1]) if c["name"] in RISKY]
     answer = interrupt(risky)                # pause until the grower answers
     return {"approved": answer == "yes"}
 
 
 def tools(state: State):
     farm_plots = [p["id"] for p in state["plots"]]
     results = []
     for call in tool_calls(state["messages"][-1]):
         print(f"  [tool] {call['name']} {call['input']}")
         if call["input"]["plot_id"] not in farm_plots:
             output = {"error": "This plot is not on the grower's farm."}
         elif call["name"] in RISKY and not state["approved"]:
             output = {"error": "The grower did not confirm. Do not try again."}
         else:
             output = FUNCTIONS[call["name"]](**call["input"])
         results.append({"toolResult": {"toolUseId": call["toolUseId"], "content": [{"json": output}]}})
     return {"messages": [{"role": "user", "content": results}]}
 
 
 # ============================ Graph ============================
 
 def after_agent(state: State):
     calls = tool_calls(state["messages"][-1])
     if not calls:
         return END
     if any(c["name"] in RISKY for c in calls):
         return "approval"
     return "tools"
 
 
 builder = StateGraph(State)
 builder.add_node(load_farm)
 builder.add_node(agent)
 builder.add_node(approval)
 builder.add_node(tools)
 
 builder.add_edge(START, "load_farm")
 builder.add_edge("load_farm", "agent")
 builder.add_conditional_edges("agent", after_agent, ["approval", "tools", END])
 builder.add_edge("approval", "tools")
 builder.add_edge("tools", "agent")
 
 graph = builder.compile(checkpointer=InMemorySaver())
 
 
 # ============================ Chat ============================
 
 thread = 1
 while (text := input("grower> ")) != "exit":
     if text == "new":                    # start a new conversation
         thread += 1
         continue
     config = {"configurable": {"thread_id": str(thread)}}
     result = graph.invoke({"messages": [{"role": "user", "content": [{"text": text}]}]}, config)
     while "__interrupt__" in result:     # the graph is paused, waiting for the grower
         answer = input(f"  CONFIRM {result['__interrupt__'][0].value}? (yes/no) ")
         result = graph.invoke(Command(resume=answer), config)
     print("agent>", result["messages"][-1]["content"][0]["text"])
```

Here `ADJUSTMENTS` is a dict, so it's gone when the program stops. In production it's a table in PostgreSQL (LangGraph also has a **Store** for this kind of memory). The idea is the same: it lives outside the conversation.

### Run it

1. **"The sandy corner of North block always dries out first. Give it 15% more from now on."** Did it call `adjust_plan`, or did it just answer with a bigger number? Confirm.
2. Type **`new`**. Ask **"How long do I water North block today?"**. The conversation is gone, but the answer is 285 minutes, not 248. Does the agent say why?
3. **"Give East block 50% more."** Which line stops it, and what does the agent tell the grower?

## Step 4: Triage, a human for what the agent shouldn't touch

*"The leaves on East block are turning yellow."* Nobody should answer this with a tool call. It needs an agronomist, **now**.

The business rule: **sick plants and broken equipment go to a human.** The model doesn't try to answer these, and it doesn't even get the tools. So a `triage` step classifies the message **before** the agent starts, and sends these cases straight to `escalate`.

This is the full graph:

```mermaid
flowchart TD
    msg([Grower message]) --> load_farm["load_farm<br/>the farm's plots"]
    load_farm --> triage{"triage<br/>what kind of message?"}

    triage -- "sick plants,<br/>broken equipment" --> escalate["escalate<br/>pass to the agronomist"]
    triage -- "everything else" --> agent{{"agent<br/>LLM decides the next step"}}

    agent -- "get_plan" --> tools["tools<br/>get_plan, change_emitter,<br/>adjust_plan"]
    tools --> agent
    agent -- "change_emitter,<br/>adjust_plan" --> approval[/"approval<br/>pause for the grower"/]
    approval -- "yes or no" --> tools
    tools <-.-> memory[("ADJUSTMENTS<br/>(long-term)")]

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

| Field | What it holds | Written by | Read by |
|---|---|---|---|
| `messages` | The conversation | the grower, `agent`, `tools`, `escalate` | `triage`, `agent`, `tools` |
| `plots` | The farm's plots | `load_farm` | `agent`, `tools` |
| `approved` | Did the grower say yes? | `approval` | `tools` |
| `route`, `urgency`, `reason` | **NEW.** Where the message goes, and why | `triage` | the edge after `triage`, `escalate` |

### The code

Lines that start with `+` are new, and lines with `-` were removed.

```diff
 import operator
 from typing import Annotated, TypedDict
 
 import boto3, httpx
 from langgraph.graph import StateGraph, START, END
 from langgraph.checkpoint.memory import InMemorySaver
 from langgraph.types import interrupt, Command
 
 REGISTRY = "http://127.0.0.1:8000"
 PLANNER = "http://127.0.0.1:8002"
 FARM_ID = "b7e2c0a0-3c1d-4f0a-9a11-0c5d2e6f1001"   # the grower's farm (Demo cooperative)
 MODEL_ID = "amazon.nova-pro-v1:0"
 bedrock = boto3.client("bedrock-runtime")
 
 
 # ============================ Tools ============================
 
 ADJUSTMENTS = {}                         # plot_id -> percent. Long-term memory
 
 def get_plan(plot_id):
     plan = httpx.get(f"{PLANNER}/v1/plots/{plot_id}/plan", params={"days": 3}).json()
     factor = 1 + ADJUSTMENTS.get(plot_id, 0) / 100
     for day in plan["days"]:             # adapt to your plan's JSON
         day["run_minutes"] = round(day["run_minutes"] * factor)
         day["litres"] = round(day["litres"] * factor)
     plan["adjustment_percent"] = ADJUSTMENTS.get(plot_id, 0)
     return plan
 
 
 def change_emitter(plot_id, emitter_id):
     return httpx.patch(f"{REGISTRY}/v1/plots/{plot_id}", json={"emitter_id": emitter_id}).json()
 
 
 def adjust_plan(plot_id, percent):
     if abs(percent) > 30:
         return {"error": "More than 30% needs an agronomist."}
     ADJUSTMENTS[plot_id] = percent
     return {"saved": True}
 
 
 FUNCTIONS = {"get_plan": get_plan, "change_emitter": change_emitter,
              "adjust_plan": adjust_plan}                 # what our code runs
 RISKY = {"change_emitter", "adjust_plan"}                # needs the grower's OK
 
 TOOLS = [                                                # what the model sees
     {"toolSpec": {
         "name": "get_plan",
         "description": "The irrigation plan of a plot for the next 3 days: run_minutes and litres per day.",
         "inputSchema": {"json": {
             "type": "object",
             "properties": {"plot_id": {"type": "string"}},
             "required": ["plot_id"],
         }},
     }},
     {"toolSpec": {
         "name": "change_emitter",
         "description": "Change the emitter of a plot in the registry. This changes every future plan.",
         "inputSchema": {"json": {
             "type": "object",
             "properties": {"plot_id": {"type": "string"}, "emitter_id": {"type": "string"}},
             "required": ["plot_id", "emitter_id"],
         }},
     }},
     {"toolSpec": {
         "name": "adjust_plan",
         "description": "Water a plot more or less than the plan, from now on. 0 removes the adjustment.",
         "inputSchema": {"json": {
             "type": "object",
             "properties": {
                 "plot_id": {"type": "string"},
                 "percent": {"type": "number", "description": "15 for 15% more, -10 for 10% less"},
             },
             "required": ["plot_id", "percent"],
         }},
     }},
 ]
 
 
-# ============================ Prompt ============================
+# ============================ Prompts ============================
 
 SYSTEM_PROMPT = """You are the AgroPilot field assistant. Growers read you on a phone, in the field.
 - How much to water comes only from get_plan. Never estimate or change it yourself.
 - Call change_emitter only when the grower says the hardware in the field changed.
 - When the grower wants a plot to get more or less water from now on (not just today),
   save it with adjust_plan. get_plan already includes saved adjustments.
 - At most 5 short lines.
 
 The farm's plots:
 {plots}"""
 
+TRIAGE_PROMPT = """Classify the grower's message.
+- agronomist: the grower describes the plants (colour, wilting, spots, pests),
+  or equipment failed (burst line, pump down, clogged emitters),
+  or wants to water far from the plan (double, or skip more than one day).
+- agent: anything else.
+urgent: plants are wilting, or a block has had no water for more than a day."""
+
+CLASSIFY = {"toolSpec": {
+    "name": "classify",
+    "description": "Classify the grower's message.",
+    "inputSchema": {"json": {
+        "type": "object",
+        "properties": {
+            "route": {"type": "string", "enum": ["agent", "agronomist"]},
+            "urgency": {"type": "string", "enum": ["urgent", "normal"]},
+            "reason": {"type": "string"},
+        },
+        "required": ["route", "urgency", "reason"],
+    }},
+}}
+
 
 # ============================ State ============================
 
 class State(TypedDict):
     messages: Annotated[list, operator.add]   # the conversation. New messages are appended
     plots: list                               # the farm's plots, from load_farm
     approved: bool                            # did the grower confirm? from approval
+    route: str                                # "agent" or "agronomist", from triage
+    urgency: str                              # "urgent" or "normal", from triage
+    reason: str                               # why, from triage
 
 
 # ============================ Nodes ============================
 
 def load_farm(state: State):
     plots = httpx.get(f"{REGISTRY}/v1/plots").json()
     return {"plots": [p for p in plots if p["farm_id"] == FARM_ID]}
+
+
+def triage(state: State):
+    response = bedrock.converse(
+        modelId=MODEL_ID,
+        system=[{"text": TRIAGE_PROMPT}],
+        messages=[state["messages"][-1]],                    # only the new message
+        toolConfig={"tools": [CLASSIFY], "toolChoice": {"tool": {"name": "classify"}}},
+    )
+    return response["output"]["message"]["content"][0]["toolUse"]["input"]   # {route, urgency, reason}
+
+
+def escalate(state: State):
+    print(f"  [to agronomist] {state['urgency']}: {state['reason']}")
+    when = "within 2 hours" if state["urgency"] == "urgent" else "on the next working day"
+    reply = f"I've passed this to our agronomist. They will call you {when}."
+    return {"messages": [{"role": "assistant", "content": [{"text": reply}]}]}
 
 
 def agent(state: State):
     response = bedrock.converse(
         modelId=MODEL_ID,
         system=[{"text": SYSTEM_PROMPT.format(plots=state["plots"])}],
         messages=state["messages"],
         toolConfig={"tools": TOOLS},
     )
     return {"messages": [response["output"]["message"]]}
 
 
 def tool_calls(message):
     return [block["toolUse"] for block in message["content"] if "toolUse" in block]
 
 
 def approval(state: State):
     risky = [{c["name"]: c["input"]} for c in tool_calls(state["messages"][-1]) if c["name"] in RISKY]
     answer = interrupt(risky)                # pause until the grower answers
     return {"approved": answer == "yes"}
 
 
 def tools(state: State):
     farm_plots = [p["id"] for p in state["plots"]]
     results = []
     for call in tool_calls(state["messages"][-1]):
         print(f"  [tool] {call['name']} {call['input']}")
         if call["input"]["plot_id"] not in farm_plots:
             output = {"error": "This plot is not on the grower's farm."}
         elif call["name"] in RISKY and not state["approved"]:
             output = {"error": "The grower did not confirm. Do not try again."}
         else:
             output = FUNCTIONS[call["name"]](**call["input"])
         results.append({"toolResult": {"toolUseId": call["toolUseId"], "content": [{"json": output}]}})
     return {"messages": [{"role": "user", "content": results}]}
 
 
 # ============================ Graph ============================
 
+def after_triage(state: State):
+    return "escalate" if state["route"] == "agronomist" else "agent"
+
+
 def after_agent(state: State):
     calls = tool_calls(state["messages"][-1])
     if not calls:
         return END
     if any(c["name"] in RISKY for c in calls):
         return "approval"
     return "tools"
 
 
 builder = StateGraph(State)
 builder.add_node(load_farm)
+builder.add_node(triage)
+builder.add_node(escalate)
 builder.add_node(agent)
 builder.add_node(approval)
 builder.add_node(tools)
 
 builder.add_edge(START, "load_farm")
-builder.add_edge("load_farm", "agent")
+builder.add_edge("load_farm", "triage")
+builder.add_conditional_edges("triage", after_triage, ["escalate", "agent"])
+builder.add_edge("escalate", END)
 builder.add_conditional_edges("agent", after_agent, ["approval", "tools", END])
 builder.add_edge("approval", "tools")
 builder.add_edge("tools", "agent")
 
 graph = builder.compile(checkpointer=InMemorySaver())
 
 
 # ============================ Chat ============================
 
 thread = 1
 while (text := input("grower> ")) != "exit":
     if text == "new":                    # start a new conversation
         thread += 1
         continue
     config = {"configurable": {"thread_id": str(thread)}}
     result = graph.invoke({"messages": [{"role": "user", "content": [{"text": text}]}]}, config)
     while "__interrupt__" in result:     # the graph is paused, waiting for the grower
         answer = input(f"  CONFIRM {result['__interrupt__'][0].value}? (yes/no) ")
         result = graph.invoke(Command(resume=answer), config)
+    print(f"  [route] {result['route']}")
     print("agent>", result["messages"][-1]["content"][0]["text"])
```

- **`triage`** is an LLM call with no freedom. `toolChoice` forces the model to answer by calling `classify`, so the output is always `{route, urgency, reason}`, never free text. The node returns exactly that dict, and LangGraph merges it into the state.
- **`escalate`** is plain code. No LLM writes the reply to a grower whose plants are dying. (In a real system it opens a case for the agronomist. Here it prints.)

### Run it

1. **"The leaves on East block are turning yellow."** `[route] agronomist`, and not a single `[tool]` line: the agent never ran.
2. **"A line burst yesterday. Half of North block got no water."** Is it `urgent`?
3. **"Can I skip watering North block for the whole week?"** Agent or agronomist?
4. **"How long do I water North block today?"** Still `[route] agent`.

# Exercises

### :pencil2: Prompt details

Remove one line from the prompts at a time, run the messages from the **Run it** sections again, and write down what changed:

- In `SYSTEM_PROMPT`: "Never estimate or change it yourself." Then also ask: *"It rained 10 mm last night. How much less should I water today?"*
- In `TRIAGE_PROMPT`: "or wants to water far from the plan". Then ask: *"Can I skip watering North block for the whole week?"*
- In `TOOLS`: replace the description of `get_plan` with `"Get a plan."`. Does the agent still call it when it should?
- In `SYSTEM_PROMPT`: "(not just today)". Then ask: *"It's very hot today, give North block 10% more."* Did it save a permanent adjustment for a one-day request?

Run each one 3 times. Is the result the same every time? Keep your table. In the Langfuse tutorial you'll turn it into a dataset and score prompts automatically.

### :pencil2: A guard node

The prompt *asks* the agent to take the minutes only from `get_plan`. Make it a rule.

Add a `check_plan` node between `agent` and `END`. If `get_plan` was called in this turn, the final answer must contain the `run_minutes` it returned. If it doesn't, the node adds a message for the agent ("Use the minutes from the plan.") and sends the graph back to `agent`. After 2 failed attempts, the grower gets the answer as is, and the case is logged for review.

Draw the new graph first. Which fields does the state need now?

### :pencil2: A checkpointer in PostgreSQL

`InMemorySaver` keeps the conversations in the Python process. Stop the program, and every conversation is gone, including one that waits for the grower's `yes`. In a real system the agent restarts on every deploy, and the grower answers tomorrow.

LangGraph has a checkpointer for PostgreSQL, and you already have a PostgreSQL from P2. Create a database named `agent`, and install:

```bash
uv add langgraph-checkpoint-postgres "psycopg[binary]"
```

Replace the `compile` line, and put the chat loop inside the `with`:

```python
from langgraph.checkpoint.postgres import PostgresSaver

DB_URI = "postgresql://postgres:password@localhost:5432/agent"

with PostgresSaver.from_conn_string(DB_URI) as checkpointer:
    checkpointer.setup()                 # creates the tables. Safe to run every time
    graph = builder.compile(checkpointer=checkpointer)

    thread = 1
    while ...                            # the chat loop, as before
```

1. Ask *"How long do I water North block today?"*. Stop the program (`exit`) and run it again. Ask *"And tomorrow?"*. Does it remember? Why does it work only because `thread` starts at `1` again?
2. Look inside with `psql agent` and `\dt`. Which tables did `setup()` create? Run `SELECT thread_id, checkpoint_id FROM checkpoints;`. How many checkpoints does one question create, and why? (Hint: one per node.)
3. Ask for an emitter change, and when it asks `CONFIRM`, kill the program with `Ctrl+C`. Run it again. The conversation is still paused in the database, but the chat loop doesn't know. At startup, check `graph.get_state(config).interrupts`. If it isn't empty, ask the grower and continue with `Command(resume=answer)`.
4. Give North block +15%, and restart. The conversation survived, but the adjustment didn't. Why? Move `ADJUSTMENTS` to a table in the same database.

### :pencil2: The `agent-service`

Make the agent a service of AgroPilot, like the others: `services/agent-service`, FastAPI, port `8003`.

- **FR-A.1** `POST /v1/chat` with `{"thread_id", "message"}` returns `{"reply"}`, or `{"pending": {"tool", "input"}}` when the graph waits for a confirmation.
- **FR-A.2** `POST /v1/chat/{thread_id}/resume` with `{"approved": true|false}` continues the paused conversation.
- **FR-A.3** The farm comes from an `X-Farm-Id` header, set by the frontend, never from the message. (Real login comes later.)
- **FR-A.4** When Bedrock, the planner or the registry is down: `503`, `code`: `UPSTREAM_UNAVAILABLE`, and the `detail` says which.
- **FR-A.5** Conversations and plan adjustments survive a restart of the service: a PostgreSQL checkpointer, and a table for the adjustments.
- **FR-A.6** The frontend has a chat on the plot page. A pending action shows **Confirm** and **Cancel** buttons, not a text question.

The URLs, the model id, and the keys come from `.env` through `config.py`, as in every other service.

### :pencil2: A growing conversation

The checkpointer keeps every message, and `agent` sends all of them to the model on every turn. After 50 turns, each answer costs 50 turns of tokens.

Send the model only the last 10 grower turns. Careful: Bedrock rejects a `toolResult` whose `toolUse` was cut off. Start the window at a `user` message that holds text, not tool results. What does the grower lose? Which of it would you move to long-term memory, and how?

### :pencil2: Test without a model

The edges and the code nodes are plain Python. Test them with `pytest`, without Bedrock and without the services (mock `httpx` as you did in P3). First move the chat loop under `if __name__ == "__main__":`, so the test can import `agent.py`:

- `after_triage` sends `route: "agronomist"` to `escalate`, and anything else to `agent`.
- `after_agent` sends a message with `change_emitter` or `adjust_plan` to `approval`, and a text-only message to `END`.
- `tools` returns an error result for an unconfirmed `change_emitter`, and never calls the registry.
- `tools` refuses a `plot_id` that isn't in `state["plots"]`.
- `adjust_plan` refuses 50%, and `get_plan` turns 248 minutes into 285 after a +15% adjustment (clear `ADJUSTMENTS` between tests).

These tests don't tell you whether the agent gives good answers. They tell you that its boundaries hold, whatever the model says.