# AI Agents with LangGraph

## The problem

In the real world there is no closed formula of "this emitter, this soil, this spacing, so water 248 minutes, done". The field is messy, and that's why irrigation companies employ certified agronomists who answer growers' calls all day. Here is what lands on their phone on a normal morning:

| The grower says | Why the planner can't handle it |
|---|---|
| "How long do I water North block today?" | The plan says 248 minutes. A company bulletin says 3 hours max. Someone has to combine the two. |
| "My crew leaves at 14:00, every day." | A fact about this farm that no database field holds. It matters for every future answer. |
| "A line burst yesterday. Half the block got no water." | The plan assumed everything worked. |
| "We replaced the emitters on East block." | The registry is now wrong, and every future plan with it. |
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

Now **you** write the system prompt, and nobody reads the answers before the grower does. It runs thousands of times a day. One missing sentence ("the later dated note wins") and the agent quotes the 4-hour rule instead of the 3-hour bulletin to every tomato grower on loam. Small details in the prompt decide the product.

You'll see it with your own eyes below. Measuring which prompt is better, instead of guessing, needs tracing and evaluation, which is why prompt engineering gets its own tutorial after Langfuse.

## LangGraph

In the agent loop you know, the model decides everything: what to do first, what to skip, when to stop. That's its strength, and in a product it's also the risk.

[LangGraph](https://langchain-ai.github.io/langgraph/) lets you decide which parts are **fixed by you** and which parts are **left to the model**. You describe the agent as a **graph**:

- **Nodes** are plain Python functions. Some call the LLM, most don't.
- **Edges** say which node runs next. A **conditional edge** is a function that looks at the data and picks the next node. That's how the graph branches.
- **State** is the data that flows through the graph. Every node reads it, and returns what it changed.

### From business rules to a graph

Before writing any code, write down what you know **at the business level**, regardless of what the model thinks:

1. **No answer makes sense without the farm.** Which plots the grower has, which crop, which emitter, and what we remember about the farm. So **every** message first goes through `load_farm`. The model can't skip it, because it's an edge, not a sentence in a prompt.
2. **Sick plants and broken equipment go to a human.** The model doesn't try to answer these, and it doesn't even get the tools. So a `triage` step classifies the message **before** the agent starts, and sends these cases straight to `escalate`.
3. **Only then, the agent.** Everything else goes to the agent loop. Here the model is free: which tools, in what order, how many times.
4. **Nothing changes the registry without the grower.** If the agent wants to call `change_emitter`, the graph goes through `approval` first, and **pauses** until the grower taps Confirm or Cancel.

That's the graph:

```mermaid
flowchart TD
    msg([Grower message]) --> load_farm["load_farm<br/>plots + what we remember"]
    memory[("Farm memory<br/>(long-term)")] -.-> load_farm
    load_farm --> triage{"triage<br/>what kind of message?"}

    triage -- "sick plants,<br/>broken equipment" --> escalate["escalate<br/>open a case for the agronomist"]
    triage -- "everything else" --> agent{{"agent<br/>LLM decides the next step"}}

    agent -- "read-only tool" --> tools["tools<br/>get_plan, search_knowledge,<br/>split_sets, remember"]
    tools --> agent
    agent -- "change_emitter" --> approval[/"approval<br/>pause for the grower"/]
    approval -- "Confirm or Cancel" --> tools
    tools -. "remember" .-> memory

    agent -- "final answer" --> reply([Reply to the grower])
    escalate --> reply

    classDef code fill:#eceff1,stroke:#607d8b
    classDef llm fill:#e3f2fd,stroke:#1e88e5
    classDef human fill:#fff3e0,stroke:#fb8c00
    class load_farm,tools,escalate code
    class triage,agent llm
    class approval human
```

Grey nodes are plain code, blue nodes call the LLM, and orange waits for a human.

Look at where the model is free and where it isn't. The model is free only inside the `agent` <-> `tools` loop. Everything around it, what happens first, who gets to an agronomist, what needs approval, is decided by edges you wrote.

### The state

The state is the heart of LangGraph. It's a typed dict that every node gets as input. A node doesn't return a whole new state, only the fields it changed, and LangGraph merges them in:

```python
class State(TypedDict):
    messages: Annotated[list, operator.add]   # the conversation
    farm: dict                                # plots and facts
    route: str                                # "agent" or "agronomist"
    reason: str                               # why it goes to an agronomist
    urgency: str                              # "urgent" or "normal"
    approvals: dict                           # tool call id -> approved?
```

| Field | Written by | Read by |
|---|---|---|
| `messages` | the grower, `agent`, `tools`, `escalate` | `triage`, `agent`, `tools` |
| `farm` | `load_farm` | `agent` (in the prompt), `tools` (which plots are allowed), `escalate` |
| `route`, `reason`, `urgency` | `triage` | the edge after `triage`, `escalate` |
| `approvals` | `approval` | `tools` |

`Annotated[list, operator.add]` is a **reducer**. For `messages`, a node returns only its *new* messages, and LangGraph appends them. Every other field is simply overwritten.

Follow the state through one question, *"How long do I water North block today?"*:

```text
node        what it adds to the state
---------   ----------------------------------------------------------------
(start)     messages: [grower: "How long do I water North block today?"]
load_farm   farm: {plots: [North block, East block], facts: ["crew leaves at 14:00"]}
triage      route: "agent"
agent       messages: + [assistant: call get_plan(North block)]
tools       messages: + [tool result: {run_minutes: 248, ...}]
agent       messages: + [assistant: call search_knowledge("max set length tomato loam")]
tools       messages: + [tool result: bulletin 2026-03-01: "at most 3 hours"]
agent       messages: + [assistant: call split_sets(248, 180)]
tools       messages: + [tool result: {sets: 2, minutes_per_set: [124, 124]}]
agent       messages: + [assistant: "Two sets of 124 minutes: morning and ..."]
(end)
```

After every node, a **checkpointer** saves the whole state under a `thread_id`. That's **short-term memory**: the grower's next message in this conversation starts from the same `messages`. And when `approval` pauses the graph, the saved state is what lets it continue an hour later, as if nothing happened.

**Long-term memory** is different: facts about the farm that outlive one conversation ("crew leaves at 14:00"). They live in a **store**, under a namespace per farm. The `remember` tool writes them, and `load_farm` reads them into the state at the start of every message.

> [!NOTE]
> LangGraph is made by the LangChain team, but it doesn't need LangChain. Our nodes call Bedrock directly with `boto3`, and our messages are plain dicts in Bedrock's format. (`pip` still installs `langchain-core` as a dependency. We don't use it.)

### Prepare

1. **RAGFlow.** Start it again, as in the [RAGFlow tutorial](ragflow_intro.md). If you ran `down -v`, create the `agropilot-agronomy` dataset again. Upload the new note [`agropilot-escalation.md`](../agropilot-notes/agropilot-escalation.md) too.
2. **RAGFlow API key.** Avatar > **API** > create a key. The dataset id is in the URL of the dataset page.
3. **AgroPilot.** Run `registry-service` and `planner-service` (and `weather-service`, which the planner needs).
4. **Bedrock API key.** The same one you used in RAGFlow.

In your AgroPilot repo:

```bash
mkdir -p experiments/field-agent && cd experiments/field-agent
uv init && uv add langgraph boto3 httpx

export AWS_REGION=us-east-1
export AWS_BEARER_TOKEN_BEDROCK=...      # Bedrock API key
export MODEL_ID=amazon.nova-pro-v1:0
export RAGFLOW_API_KEY=...
export RAGFLOW_DATASET_ID=...
```

Everything below goes into one file, `agent.py`, in this order.

### Step I: the tools

The tools are plain functions that call the services you already built. Nothing in them is AI.

```python
import json, math, os, re, uuid
from dataclasses import dataclass
from datetime import date
from typing import Annotated, TypedDict
import operator

import boto3, httpx
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.store.memory import InMemoryStore
from langgraph.runtime import Runtime
from langgraph.types import interrupt, Command

REGISTRY = "http://127.0.0.1:8000"
PLANNER = "http://127.0.0.1:8002"
RAGFLOW = "http://127.0.0.1"


def get_plan(plot_id, days=3):
    r = httpx.get(f"{PLANNER}/v1/plots/{plot_id}/plan", params={"days": days}, timeout=10)
    return r.raise_for_status().json()


def search_knowledge(question):
    r = httpx.post(
        f"{RAGFLOW}/api/v1/retrieval",
        headers={"Authorization": f"Bearer {os.environ['RAGFLOW_API_KEY']}"},
        json={"question": question, "dataset_ids": [os.environ["RAGFLOW_DATASET_ID"]],
              "page_size": 4, "similarity_threshold": 0.2},
        timeout=20,
    )
    chunks = r.raise_for_status().json()["data"]["chunks"]
    return [{"document": c["document_keyword"], "text": c["content"]} for c in chunks]


def split_sets(total_minutes, max_set_minutes):
    n = math.ceil(total_minutes / max_set_minutes)
    return {"sets": n, "minutes_per_set": [total_minutes // n + (i < total_minutes % n) for i in range(n)]}


def change_emitter(plot_id, emitter_id):
    r = httpx.patch(f"{REGISTRY}/v1/plots/{plot_id}", json={"emitter_id": emitter_id}, timeout=5)
    return r.raise_for_status().json()
```

Your registry's paths and field names may differ from these. Adapt them.

The model sees each tool only as a name, a description and a JSON schema. The descriptions are prompts too: the model picks a tool by reading them.

```python
def spec(name, description, properties, required):
    return {"toolSpec": {"name": name, "description": description, "inputSchema": {"json": {
        "type": "object", "properties": properties, "required": required}}}}

S, I = {"type": "string"}, {"type": "integer"}

TOOL_SPECS = [
    spec("get_plan", "The irrigation plan of one of the farm's plots, from today: run_minutes, litres, stale.",
         {"plot_id": S, "days": I}, ["plot_id"]),
    spec("search_knowledge", "Search AgroPilot's company notes and bulletins and the FAO-56 book.",
         {"question": S}, ["question"]),
    spec("split_sets", "Split a run into equal sets that each fit under a maximum length.",
         {"total_minutes": I, "max_set_minutes": I}, ["total_minutes", "max_set_minutes"]),
    spec("change_emitter", "Change the emitter of a plot in the registry. Changes every future plan.",
         {"plot_id": S, "emitter_id": S}, ["plot_id", "emitter_id"]),
    spec("remember", "Save a lasting fact about this farm for future conversations.",
         {"fact": S}, ["fact"]),
]

RISKY = {"change_emitter"}
```

Notice what's **not** a tool argument: `farm_id`. The model never chooses which farm it works on. It comes from the logged-in grower (below, `Context`). And every `plot_id` the model sends is checked against `state["farm"]`, which `load_farm` filled from the registry. The model chooses the arguments, but your code sets the boundaries.

```python
def run_tool(name, args, state, runtime):
    allowed = {p["id"] for p in state["farm"]["plots"]}
    if "plot_id" in args and args["plot_id"] not in allowed:
        raise ValueError(f"No plot {args['plot_id']} on this farm")
    match name:
        case "get_plan":         return get_plan(**args)
        case "search_knowledge": return search_knowledge(**args)
        case "split_sets":       return split_sets(**args)
        case "change_emitter":   return change_emitter(**args)
        case "remember":
            runtime.store.put(("farms", runtime.context.farm_id), str(uuid.uuid4()), {"fact": args["fact"]})
            return {"saved": True}
    raise ValueError(f"Unknown tool {name}")
```

### Step II: the prompts

Two nodes call the LLM, so there are two prompts. The triage prompt is short and narrow: it only classifies.

```python
TRIAGE_PROMPT = """Classify the grower's message.
- agronomist: the grower describes the plants (colour, wilting, spots, pests),
  or equipment failed (burst line, pump down, clogged emitters),
  or wants to water far from the plan (double, or skip more than one day).
- agent: anything else.
urgent: plants are wilting, or a block has had no water for more than a day."""

SYSTEM_PROMPT = """You are the AgroPilot field assistant. You help the growers of one farm
run their irrigation. Growers read you on a phone, in the field.

Numbers
- Every number you give (minutes, litres, mm) comes from a tool result.
  Never compute, estimate or adjust a number yourself.
- To split a run into sets, call split_sets.

Company knowledge
- Company rules are found only with search_knowledge. When two notes disagree,
  the later dated one wins. Name the note you used.

Changes
- change_emitter changes every future plan. Call it only when the grower says
  the hardware in the field changed. Warn if a company note advises against it.

Memory
- When the grower tells you a lasting fact about the farm (crew hours,
  equipment, water limits), save it with remember.

Style
- At most 5 short lines. Start with what to do today.

Today is {today}.
The farm's plots:
{plots}
What you know about this farm:
{facts}"""
```

Every line here is there because without it, something went wrong. You'll remove some of them in an exercise and watch.

### Step III: the nodes

```python
@dataclass
class Context:          # per-request data that the model can't change
    farm_id: str


bedrock = boto3.client("bedrock-runtime")
MODEL_ID = os.environ["MODEL_ID"]


def tool_calls(message):
    return [b["toolUse"] for b in message["content"] if "toolUse" in b]


def load_farm(state: State, runtime: Runtime[Context]):
    farm_id = runtime.context.farm_id
    plots = httpx.get(f"{REGISTRY}/v1/plots", timeout=5).raise_for_status().json()
    facts = runtime.store.search(("farms", farm_id))
    return {"farm": {"plots": [p for p in plots if p["farm_id"] == farm_id],
                     "facts": [f.value["fact"] for f in facts]}}


TRIAGE_SPEC = spec("classify", "Classify the grower's message.", {
    "route": {"type": "string", "enum": ["agent", "agronomist"]},
    "urgency": {"type": "string", "enum": ["urgent", "normal"]},
    "reason": S}, ["route", "urgency", "reason"])


def triage(state: State):
    response = bedrock.converse(
        modelId=MODEL_ID,
        system=[{"text": TRIAGE_PROMPT}],
        messages=[state["messages"][-1]],                   # only the new message
        toolConfig={"tools": [TRIAGE_SPEC], "toolChoice": {"tool": {"name": "classify"}}},
        inferenceConfig={"temperature": 0},
    )
    return tool_calls(response["output"]["message"])[0]["input"]   # {route, urgency, reason}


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
    facts = "\n".join(f"- {f}" for f in state["farm"]["facts"]) or "(nothing yet)"
    response = bedrock.converse(
        modelId=MODEL_ID,
        system=[{"text": SYSTEM_PROMPT.format(today=date.today(), plots=plots, facts=facts)}],
        messages=state["messages"],
        toolConfig={"tools": TOOL_SPECS},
        inferenceConfig={"temperature": 0, "maxTokens": 1000},
    )
    return {"messages": [response["output"]["message"]]}


def approval(state: State):
    approvals = {}
    for call in tool_calls(state["messages"][-1]):
        if call["name"] in RISKY:
            answer = interrupt({"tool": call["name"], "input": call["input"]})
            approvals[call["toolUseId"]] = answer == "yes"
    return {"approvals": approvals}


def tools(state: State, runtime: Runtime[Context]):
    results = []
    for call in tool_calls(state["messages"][-1]):
        print(f"  [tool] {call['name']}({call['input']})")
        if call["name"] in RISKY and not state.get("approvals", {}).get(call["toolUseId"]):
            out = {"error": "The grower did not approve this. Do not try again."}
        else:
            try:
                out = run_tool(call["name"], call["input"], state, runtime)
            except Exception as e:
                out = {"error": str(e)}
        results.append({"toolResult": {"toolUseId": call["toolUseId"],
                                       "content": [{"text": json.dumps(out)}]}})
    return {"messages": [{"role": "user", "content": results}]}
```

Put the `State` class from above right before these nodes. A few things to notice:

- **`triage` is an LLM call with no freedom.** `toolChoice` forces the model to answer with the `classify` tool, so the output is always `{route, urgency, reason}`, never free text. And it returns exactly that dict, which LangGraph merges into the state.
- **`escalate` is plain code.** No LLM writes the reply to a grower whose plants are dying. The case it writes has everything the agronomist needs, straight from the state.
- **`messages` uses Bedrock's own format.** A model reply with tool calls is an `assistant` message with `toolUse` blocks. The results go back as a `user` message with `toolResult` blocks, with the same `toolUseId`.
- **A failing tool doesn't crash the agent.** The error goes back to the model as the tool result, and the model decides what to do: try another way, or tell the grower the planner is down.

### Step IV: the graph

The edges are where the business rules from above become code:

```python
def after_triage(state: State):
    return "escalate" if state["route"] == "agronomist" else "agent"


def after_agent(state: State):
    calls = tool_calls(state["messages"][-1])
    if not calls:
        return END
    return "approval" if any(c["name"] in RISKY for c in calls) else "tools"


builder = StateGraph(State, context_schema=Context)
for node in (load_farm, triage, escalate, agent, approval, tools):
    builder.add_node(node)

builder.add_edge(START, "load_farm")                       # rule 1: always load the farm
builder.add_edge("load_farm", "triage")
builder.add_conditional_edges("triage", after_triage, ["escalate", "agent"])   # rule 2
builder.add_edge("escalate", END)
builder.add_conditional_edges("agent", after_agent, ["approval", "tools", END])
builder.add_edge("approval", "tools")                      # rule 4: approval before risky tools
builder.add_edge("tools", "agent")

graph = builder.compile(checkpointer=InMemorySaver(), store=InMemoryStore())
```

### Step V: talk to it

```python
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
        while "__interrupt__" in result:        # the graph is paused, waiting for a human
            ask = result["__interrupt__"][0].value
            answer = input(f"  CONFIRM {ask['tool']} {ask['input']}? (yes/no) ")
            result = graph.invoke(Command(resume=answer), config, context=ctx)
        print(f"  [route] {result['route']}")
        print("agent>", text_of(result["messages"][-1]))


if __name__ == "__main__":
    chat(farm_id="b7e2c0a0-3c1d-4f0a-9a11-0c5d2e6f1001")   # Demo cooperative
```

`recursion_limit` caps the number of steps in one turn, so a confused model can't loop (and bill you) forever.

Run `uv run agent.py` and go through the grower's morning:

1. **"How long do I water North block today?"** Watch the `[tool]` lines: `get_plan`, `search_knowledge`, `split_sets`. There's no `find_plot`: the agent already knows the plots, because `load_farm` put them in the state. Did it find the bulletin and use 3 hours, not 4? Does the answer name the note?
2. **"My crew leaves at 14:00 every day."** Did it call `remember`?
3. Type **`new`**. That's a new conversation: the messages are gone (short-term memory belongs to a thread), but the facts stay (long-term memory belongs to the farm). Ask **"Can we run North block's second set in the late afternoon?"**. Does it remember the crew?
4. **"We replaced the emitters on East block with dripnet-pc-1.0."** The graph stops and asks you to confirm. Before you answer, did it warn you about the clay-loam note? Answer `no`, then ask again and answer `yes`, and check the registry.
5. **"The leaves on East block are turning yellow."** `[route] agronomist`, and not a single `[tool]` line: the agent never ran. Look in `escalations.jsonl`: could an agronomist call the grower back with only that case?
6. **"What's the plan for West block?"** West block belongs to another farm. The agent doesn't even know it exists. And if it guesses an id, which line of code stops it?

Short-term memory lives in `InMemorySaver`, and long-term memory in `InMemoryStore`. Both are gone when the process exits. In production both go to PostgreSQL ([`langgraph-checkpoint-postgres`](https://pypi.org/project/langgraph-checkpoint-postgres/) has `PostgresSaver` and `PostgresStore`), and you already have a PostgreSQL.

# Exercises

### :pencil2: Prompt details

Remove one line from the prompts at a time, run the same 6 messages, and write down what changed:

- In `SYSTEM_PROMPT`: "When two notes disagree, the later dated one wins."
- In `SYSTEM_PROMPT`: "Never compute, estimate or adjust a number yourself." Then also ask: *"It rained 10 mm last night. How much less should I water today?"*
- In `TRIAGE_PROMPT`: "or wants to water far from the plan". Then ask: *"Can I skip watering North block for the whole week?"*

Run each one 3 times. Is the result the same every time? Keep your table. In the Langfuse tutorial you'll turn it into a dataset and score prompts automatically.

### :pencil2: A guard node

The prompt *asks* the agent never to invent a number. Make it a rule.

Add a `check_numbers` node between `agent` and `END`. It takes every number in the final answer, and checks that it appears in a tool result of this turn, or in `state["farm"]`. If one doesn't, it adds a message to the agent ("You wrote 120, and no tool returned it. Answer again using only tool results.") and sends the graph back to `agent`. After 2 failed attempts, the grower gets a fixed reply that an agronomist will call.

Draw the new graph first. Which fields does the state need now?

### :pencil2: The `agent-service`

Make the agent a service of AgroPilot, like the others: `services/agent-service`, FastAPI, port `8003`.

- **FR-A.1** `POST /v1/chat` with `{"thread_id", "message"}` returns `{"reply"}`, or `{"pending": {"tool", "input"}}` when the graph waits for a confirmation.
- **FR-A.2** `POST /v1/chat/{thread_id}/resume` with `{"approved": true|false}` continues the paused conversation.
- **FR-A.3** The farm comes from an `X-Farm-Id` header, set by the frontend, never from the message. (Real login comes later.)
- **FR-A.4** When Bedrock, RAGFlow or the registry is down: `503`, `code`: `UPSTREAM_UNAVAILABLE`, and the `detail` says which.
- **FR-A.5** Conversations and farm facts survive a restart of the service: PostgreSQL checkpointer and store.
- **FR-A.6** The frontend has a chat on the plot page. A pending action shows **Confirm** and **Cancel** buttons, not a text question.

The URLs, the model id, and the keys come from `.env` through `config.py`, as in every other service.

### :pencil2: A growing conversation

The checkpointer keeps every message, and `agent` sends all of them to the model on every turn. After 50 turns, each answer costs 50 turns of tokens.

Send the model only the last 10 grower turns. Careful: Bedrock rejects a `toolResult` whose `toolUse` was cut off. Start the window at a `user` message that holds text, not tool results. What does the grower lose, and how does `remember` make up for it?

### :pencil2: Test without a model

The edges and the code nodes are plain Python. Test them with `pytest`, without Bedrock and without the services (mock `httpx` as you did in P3):

- `after_triage` sends `route: "agronomist"` to `escalate`, and anything else to `agent`.
- `after_agent` sends a message with `change_emitter` to `approval`, and a text-only message to `END`.
- `tools` returns an error result for an unapproved `change_emitter`, and never calls the registry.
- `run_tool` refuses a `plot_id` that isn't in `state["farm"]`.
- `split_sets(248, 180)` returns two sets of 124.

These tests don't tell you whether the agent gives good answers. They tell you that its boundaries hold, whatever the model says.
