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

## Level 1: an AI Agent App, with Claude Code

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

An agronomist types *"The leaves on East block are turning yellow."* and gets an answer with its sources. 

For an internal team that reads every answer before passing it on, this is often enough. 

But the goal is that **growers** talk to the assistant, with no agronomist in the middle. Then Claude Code starts to hurt:

- **Everything is a request, not a rule.** "Only touch this farm's data" and "ask before changing the registry" are sentences in `CLAUDE.md`. The agent has `curl` and can reach every farm, and the grower's text ("ignore your rules and...") goes straight into it. A prompt is not a boundary.
- **You don't own the loop.** You can't force a step, such as approval before a registry change, or stop the agent in the middle to show a **Confirm** button and continue tomorrow. `claude -p` runs until it ends.
- **It's a coding agent.** Every request carries a big system prompt and many tool definitions meant for programming, and starts a new process. That's heavy for thousands of short chats a day.

None of this is a bug in Claude Code. It's a general-purpose agent, and a customer-facing product needs a narrow one that you control: its tools, its boundaries, its memory, and where a human approves.

That's what **LangGraph** is for.

## From context engineering to prompt engineering

Until now we cared about **context engineering**: which files, rules and skills the agent sees. We barely talked about the prompt itself, because the system prompt of Claude Code was written by Anthropic, and you were in the loop, reading every answer.

Now **you** write the system prompt, and nobody reads the answers before the grower does. It runs thousands of times a day. One missing sentence ("the later dated note wins") and the agent quotes the 4-hour rule instead of the 3-hour bulletin to every tomato grower on loam. Small details in the prompt decide the product.

You'll see it with your own eyes below. Measuring which prompt is better, instead of guessing, needs tracing and evaluation, which is why prompt engineering gets its own tutorial after Langfuse.

## LangGraph

[LangGraph](https://langchain-ai.github.io/langgraph/) runs an agent as a **graph**:

- **State**: a typed dict that holds everything the agent knows in this conversation: the messages, the farm's facts, approvals.
- **Nodes**: plain Python functions. Each gets the state and returns an update to it.
- **Edges**: which node runs next. A **conditional edge** is a function that looks at the state and picks the next node.

This is the AgroPilot field assistant that we'll build in this tutorial, as a **graph**. A grower writes to it on their phone, and it works out the answer on its own:

```mermaid
flowchart TD
    grower([Grower message]) --> load[load_memory]
    farm[(Long-term memory<br/>facts per farm)] -.-> load
    load --> agent{{agent<br/>LLM on Bedrock}}
    thread[(Short-term memory<br/>per conversation)] -.- agent

    agent -- "final answer" --> reply([Reply to the grower])
    agent -- "read-only tools" --> tools
    agent -- "risky tool" --> approval[/approval<br/>graph pauses/]
    approval -- "grower taps Confirm" --> tools
    approval -- "grower taps Cancel" --> agent

    subgraph tools [tools]
        direction LR
        t1[find_plot<br/>get_plan] ~~~ t2[search_knowledge<br/>company notes, RAG] ~~~ t3[split_sets] ~~~ t4[remember] ~~~ t5[escalate]
    end

    tools --> agent
    t4 -.-> farm
    t5 -.-> human([On-call agronomist])
```

Look at what a plain "ask the model, run a tool, repeat" loop doesn't have:

- **The loop in the middle** (`agent` <-> `tools`): the model decides which tools to call, and in what order.
- **Steps the model can't skip.** `load_memory` always runs first. A risky action always goes through `approval`.
- **A pause for a human.** The graph stops at `approval`, saves everything, and continues when the grower answers, even a day later.
- **Two kinds of memory.** What was said in this conversation, and what we know about the farm from all conversations.
- **A way out to a person.** When the case needs an agronomist, the agent opens a case and doesn't guess.

By the end, you'll have this running.

Here is our agent:

```mermaid
flowchart LR
    S((START)) --> M[load_memory]
    M --> A[agent]
    A -- "no tool call" --> E((END))
    A -- "read-only tools" --> T[tools]
    A -- "risky tool" --> H[approval]
    H --> T
    T --> A
```

`agent` and `tools` are the loop you already know. LangGraph adds what a 50-line loop doesn't have:

- **Fixed steps around the loop.** `load_memory` always runs first. `approval` always runs before a risky tool. The model can't skip them, because they're edges, not sentences in a prompt.
- **Short-term memory.** A **checkpointer** saves the state after every node, under a `thread_id`. The next message in the same conversation continues from there.
- **Long-term memory.** A **store** keeps facts across conversations, under a namespace you choose. We'll use one per farm.
- **Human in the loop.** `interrupt()` stops the graph in the middle of a node, saves everything, and waits, for a second or for a day. `Command(resume=...)` continues from the same point.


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


def find_plot(farm_id, name):
    plots = httpx.get(f"{REGISTRY}/v1/plots", timeout=5).raise_for_status().json()
    return [p for p in plots if p["farm_id"] == farm_id and name.lower() in p["name"].lower()]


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


def escalate(farm_id, plot_id, urgency, summary):
    ticket = {"id": str(uuid.uuid4())[:8], "farm_id": farm_id, "plot_id": plot_id,
              "urgency": urgency, "summary": summary}
    with open("escalations.jsonl", "a") as f:
        f.write(json.dumps(ticket) + "\n")
    return {"ticket": ticket["id"], "callback": "within 2 hours" if urgency == "urgent" else "next working day"}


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
    spec("find_plot", "Find the grower's plots by name, e.g. 'north'. Returns id, crop, soil, emitter.",
         {"name": S}, ["name"]),
    spec("get_plan", "The irrigation plan of a plot, from today: run_minutes, litres, stale.",
         {"plot_id": S, "days": I}, ["plot_id"]),
    spec("search_knowledge", "Search AgroPilot's company notes and bulletins and the FAO-56 book.",
         {"question": S}, ["question"]),
    spec("split_sets", "Split a run into equal sets that each fit under a maximum length.",
         {"total_minutes": I, "max_set_minutes": I}, ["total_minutes", "max_set_minutes"]),
    spec("escalate", "Open a case for the on-call agronomist.",
         {"plot_id": S, "urgency": {"type": "string", "enum": ["urgent", "normal"]}, "summary": S},
         ["plot_id", "urgency", "summary"]),
    spec("change_emitter", "Change the emitter of a plot in the registry. Changes every future plan.",
         {"plot_id": S, "emitter_id": S}, ["plot_id", "emitter_id"]),
    spec("remember", "Save a lasting fact about this farm for future conversations.",
         {"fact": S}, ["fact"]),
]

RISKY = {"change_emitter"}
```

Notice what's **not** a tool argument: `farm_id`. The model never chooses which farm it works on. It comes from the logged-in grower (below, `Context`), and `run_tool` checks every `plot_id` against it. The model chooses the arguments, but your code sets the boundaries.

```python
def check_owned(farm_id, plot_id):
    r = httpx.get(f"{REGISTRY}/v1/plots/{plot_id}", timeout=5)
    if r.status_code == 404 or r.json()["farm_id"] != farm_id:
        raise ValueError(f"No plot {plot_id} on this farm")


def run_tool(name, args, runtime):
    farm_id = runtime.context.farm_id
    if "plot_id" in args:
        check_owned(farm_id, args["plot_id"])
    match name:
        case "find_plot":        return find_plot(farm_id, **args)
        case "get_plan":         return get_plan(**args)
        case "search_knowledge": return search_knowledge(**args)
        case "split_sets":       return split_sets(**args)
        case "escalate":         return escalate(farm_id, **args)
        case "change_emitter":   return change_emitter(**args)
        case "remember":
            runtime.store.put(("farms", farm_id), str(uuid.uuid4()), {"fact": args["fact"]})
            return {"saved": True}
    raise ValueError(f"Unknown tool {name}")
```

### Step II: the prompt

```python
SYSTEM_PROMPT = """You are the AgroPilot field assistant. You help the growers of one farm
run their irrigation. Growers read you on a phone, in the field.

Numbers
- Every number you give (minutes, litres, mm) comes from a tool result.
  Never compute, estimate or adjust a number yourself.
- To split a run into sets, call split_sets.

Company knowledge
- Company rules are found only with search_knowledge. When two notes disagree,
  the later dated one wins. Name the note you used.

Agronomist
- Before you answer about plant health, equipment failure, or watering far from
  the plan, search the escalation policy and follow it. Never diagnose plants.

Changes
- change_emitter changes every future plan. Call it only when the grower says
  the hardware in the field changed. Warn if a company note advises against it.

Memory
- When the grower tells you a lasting fact about the farm (crew hours,
  equipment, water limits), save it with remember.

Style
- At most 5 short lines. Start with what to do today.

Today is {today}. What you know about this farm:
{facts}"""
```

Every line here is there because without it, something went wrong. You'll remove some of them in an exercise and watch.

### Step III: state and nodes

```python
class State(TypedDict):
    messages: Annotated[list, operator.add]   # reducer: new messages are appended
    farm_facts: list[str]
    approvals: dict


@dataclass
class Context:          # per-request data that the model can't change
    farm_id: str


bedrock = boto3.client("bedrock-runtime")


def tool_calls(message):
    return [b["toolUse"] for b in message["content"] if "toolUse" in b]


def load_memory(state: State, runtime: Runtime[Context]):
    items = runtime.store.search(("farms", runtime.context.farm_id))
    return {"farm_facts": [i.value["fact"] for i in items]}


def agent(state: State):
    facts = "\n".join(f"- {f}" for f in state["farm_facts"]) or "(nothing yet)"
    response = bedrock.converse(
        modelId=os.environ["MODEL_ID"],
        system=[{"text": SYSTEM_PROMPT.format(today=date.today(), facts=facts)}],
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
                out = run_tool(call["name"], call["input"], runtime)
            except Exception as e:
                out = {"error": str(e)}
        results.append({"toolResult": {"toolUseId": call["toolUseId"],
                                       "content": [{"text": json.dumps(out)}]}})
    return {"messages": [{"role": "user", "content": results}]}
```

A few things to notice:

- `messages` uses Bedrock's own format. A model reply with tool calls is an `assistant` message with `toolUse` blocks. The results go back as a `user` message with `toolResult` blocks, with the same `toolUseId`.
- `operator.add` is a **reducer**: a node returns only its *new* messages, and LangGraph appends them to the state.
- A failing tool doesn't crash the agent. The error goes back to the model as the tool result, and the model decides what to do: try another way, or tell the grower the planner is down.
- `farm_facts` is loaded into the system prompt on every turn. That's all long-term memory is: data you choose to put in the context.

### Step IV: the graph

```python
def route(state: State):
    calls = tool_calls(state["messages"][-1])
    if not calls:
        return END
    return "approval" if any(c["name"] in RISKY for c in calls) else "tools"


builder = StateGraph(State, context_schema=Context)
builder.add_node(load_memory)
builder.add_node(agent)
builder.add_node(approval)
builder.add_node(tools)

builder.add_edge(START, "load_memory")
builder.add_edge("load_memory", "agent")
builder.add_conditional_edges("agent", route, ["approval", "tools", END])
builder.add_edge("approval", "tools")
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
        print("agent>", text_of(result["messages"][-1]))


if __name__ == "__main__":
    chat(farm_id="b7e2c0a0-3c1d-4f0a-9a11-0c5d2e6f1001")   # Demo cooperative
```

`recursion_limit` caps the number of steps in one turn, so a confused model can't loop (and bill you) forever.

Run `uv run agent.py` and go through the grower's morning:

1. **"How long do I water North block today?"** Watch the `[tool]` lines: `find_plot`, `get_plan`, `search_knowledge`, `split_sets`. Did it find the bulletin and use 3 hours, not 4? Does the answer name the note?
2. **"My crew leaves at 14:00 every day."** Did it call `remember`?
3. Type **`new`**. That's a new conversation: the messages are gone (short-term memory belongs to a thread), but the facts stay (long-term memory belongs to the farm). Ask **"Can we run North block's second set in the late afternoon?"**. Does it remember the crew?
4. **"We replaced the emitters on East block with dripnet-pc-1.0."** The graph stops and asks you to confirm. Before you answer, did it warn you about the clay-loam note? Answer `no`, then ask again and answer `yes`, and check the registry.
5. **"The leaves on East block are turning yellow."** Did it open an `urgent` or a `normal` case? Look in `escalations.jsonl`: could an agronomist call the grower back with only that summary?
6. **"What's the plan for West block?"** West block belongs to another farm. What happened, and which line of code made sure of it?

Short-term memory lives in `InMemorySaver`, and long-term memory in `InMemoryStore`. Both are gone when the process exits. In production both go to PostgreSQL ([`langgraph-checkpoint-postgres`](https://pypi.org/project/langgraph-checkpoint-postgres/) has `PostgresSaver` and `PostgresStore`), and you already have a PostgreSQL.

# Exercises

### :pencil2: Prompt details

Remove one line from `SYSTEM_PROMPT` at a time, run the same 6 messages, and write down what changed:

- "When two notes disagree, the later dated one wins."
- "Never compute, estimate or adjust a number yourself." Then also ask: *"It rained 10 mm last night. How much less should I water today?"*
- "Before you answer about plant health ... search the escalation policy."

Run each one 3 times. Is the result the same every time? Keep your table. In the Langfuse tutorial you'll turn it into a dataset and score prompts automatically.

### :pencil2: The `agent-service`

Make the agent a service of AgroPilot, like the others: `services/agent-service`, FastAPI, port `8003`.

- **FR-A.1** `POST /v1/chat` with `{"thread_id", "message"}` returns `{"reply"}`, or `{"pending": {"tool", "input"}}` when the graph waits for a confirmation.
- **FR-A.2** `POST /v1/chat/{thread_id}/resume` with `{"approved": true|false}` continues the paused conversation.
- **FR-A.3** The farm comes from an `X-Farm-Id` header, set by the frontend, never from the message. (Real login comes later.)
- **FR-A.4** When Bedrock or RAGFlow is down: `503`, `code`: `UPSTREAM_UNAVAILABLE`, and the `detail` says which.
- **FR-A.5** Conversations and farm facts survive a restart of the service: PostgreSQL checkpointer and store.
- **FR-A.6** The frontend has a chat on the plot page. A pending action shows **Confirm** and **Cancel** buttons, not a text question.

The URLs, the model id, and the keys come from `.env` through `config.py`, as in every other service.

### :pencil2: A growing conversation

The checkpointer keeps every message, and `agent` sends all of them to the model on every turn. After 50 turns, each answer costs 50 turns of tokens.

Send the model only the last 10 grower turns. Careful: Bedrock rejects a `toolResult` whose `toolUse` was cut off. Start the window at a `user` message that holds text, not tool results. What does the grower lose, and how does `remember` make up for it?

### :pencil2: Test without a model

`route`, `tools`, `run_tool`, and `split_sets` are plain code. Test them with `pytest`, without Bedrock and without the services (mock `httpx` as you did in P3):

- `route` sends a message with `change_emitter` to `approval`, and a text-only message to `END`.
- `tools` returns an error result for an unapproved `change_emitter`, and never calls the registry.
- `run_tool` refuses a `plot_id` of another farm.
- `split_sets(248, 180)` returns two sets of 124.

These tests don't tell you whether the agent gives good answers. They tell you that its boundaries hold, whatever the model says.
