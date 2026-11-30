# AI Agents with LangChain

We will start building the AI agent from the ground up.


## Step I: the LLMs

We start at the point we all know well and love: the LLM.

No matter if it's GPT, Gemini, Claude, or even [a model you run locally](https://docs.ollama.com/quickstart), models can interpret and generate text, understand intent, translate languages, summarize, and answer questions without needing specialized training for each task.

With LangChain, you can easily call hundreds of models from all major providers.

Let's install the LangChain package and some of the most popular model providers:

```bash 
pip install langchain[openai] langchain[anthropic] langchain[google-genai]
```

To initialize a model:

```python
import os
from langchain.chat_models import init_chat_model

os.environ["OPENAI_API_KEY"] = "sk-..."

model = init_chat_model("openai:gpt-5.4-mini")
```

Then you can call the model with a prompt:

```python
response = model.invoke("Why do parrots talk?")
```

## Step II: Tool calling 

Did you know that in addition to text generation, many modern models can **request** to **call tools** that perform tasks such as fetching data from a database, searching the web, or running code?

Let's define a tool that calls the Yolo API:

```python
from langchain.tools import tool
import requests

@tool
def detect_objects() -> str:
    """Detect and identify objects in the image provided by the user using YOLO object detection."""

    image_file = ... # get the image file from the user input

    return requests.post("http://localhost:8080/predict", files={"file": image_file}).text
```

The `@tool` decorator converts the function into a tool that LangChain can use.

To make this tool available to the model, we pass it in the `tools` argument when creating the agent:

```python
import os
from langchain.chat_models import init_chat_model

os.environ["OPENAI_API_KEY"] = "sk-..."

model = init_chat_model("openai:gpt-5.4-mini")
model_with_tools = model.bind_tools([detect_objects])
```

Now, upon the following example user prompt `hey what do you see in the image attached to my message?`, the LLM model (assuming supporting tool calling), based on the conversation context, can return a response containing a specific *request* to invoke this tool function, including the arguments it wants to pass.



```python
response = model_with_tools.invoke("hey what do you see in the image attached to my message? SOME_IMG_BASE64_STRING")
for tool_call in response.tool_calls:
    if tool_call['name'] == "detect_objects":
        tool_response = detect_objects.invoke(tool_call)
```

> [!IMPORTANT]
> Tools must be well-documented: informative and concise function’s docstring and typed argument names become part of the model's prompt.


## Step III: Agent = Model + Harness


An AI agent is a model calling tools in a loop until a given task is complete.

```mermaid
flowchart TD
    Request([request]) --> Model[model]

    Model -->|action| Tools[tools]
    Tools -->|observation| Model

    Model -.-> Result([result])
```

Your job as an agent developer is to create and manage the **harness**, i.e. get the right model, the right context at the right time for the given task.

A harness is everything around that loop:

- The model you choose to work with
- The prompts you provide
- The tools you provide
- Any middleware that shapes its behavior.


### The Agentic Loop

Here is a minimal, complete agentic loop:

```python
import os
import requests
from langchain.chat_models import init_chat_model
from langchain.tools import tool

os.environ["OPENAI_API_KEY"] = "sk-..."

@tool
def detect_objects() -> str:
    """Detect and identify objects in the image provided by the user using YOLO object detection."""
    with open("beatles.jpeg", "rb") as f:
        response = requests.post("http://localhost:8080/predict", files={"file": f})
    return response.text

llm = init_chat_model("openai:gpt-5.4-mini")
llm_with_tools = llm.bind_tools([detect_objects])

def run_agent(user_message: str) -> str:
    messages = [
        {"role": "system", "content": "You are a helpful vision assistant."},
        {"role": "user",   "content": user_message},
    ]

    while True:
        response = llm_with_tools.invoke(messages)
        messages.append(response)          # always record the model's reply

        # No tool calls → model has produced its final answer
        if not response.tool_calls:
            return response.content

        # Execute each tool the model requested
        for tool_call in response.tool_calls:
            if tool_call["name"] == "detect_objects":
                result = detect_objects.invoke(tool_call)
                messages.append({
                    "role": "tool",
                    "tool_call_id": tool_call["id"],
                    "content": str(result),
                })
        # Loop back: let the model see the tool results and decide what to do next

print(run_agent("How many people are in this image?"))
```

Two notes:

- Every model response goes into `messages`, even ones that only request tool calls. The model must see its own prior requests in the conversation history.
- The loop exits only when the model returns a reply with no tool calls - that is its final answer.

### Message Types

As can be seen, under the hood, LangChain sends the `messages` list to the LLM API as a plain JSON array. Each message has a **role** and a **content**.


Here is what the `messages` list actually looks like at each stage of the loop, in raw JSON form:

- After the first human message, before the first LLM call:

```json
[
  { "role": "system",    "content": "You are a helpful vision assistant." },
  { "role": "user",      "content": "How many people are in this image?" }
]
```

- After the model responds with a tool-call request (`AIMessage`):

```json
[
  { "role": "system",    "content": "You are a helpful vision assistant." },
  { "role": "user",      "content": "How many people are in this image?" },
  {
    "role": "assistant",
    "content": null,
    "tool_calls": [
      {
        "id": "call_abc123",
        "type": "function",
        "function": { "name": "detect_objects", "arguments": "{}" }
      }
    ]
  }
]
```

Note: `content` is `null` here - the model produced no text, only a tool-call request.

- After the tool result is appended:

```json
[
  { "role": "system",    "content": "You are a helpful vision assistant." },
  { "role": "user",      "content": "How many people are in this image?" },
  {
    "role": "assistant",
    "content": null,
    "tool_calls": [{ "id": "call_abc123", "function": { "name": "detect_objects", "arguments": "{}" } }]
  },
  {
    "role": "tool",
    "tool_call_id": "call_abc123",
    "content": "{\"detections\": [{\"label\": \"person\", \"score\": 0.95}, {\"label\": \"person\", \"score\": 0.88}]}"
  }
]
```

The `tool_call_id` ties the result back to the specific request - the model uses this to understand which tool call produced which result.

- Final model response:

```json
[
  ...,
  { "role": "assistant", "content": "There are 2 people in the image." }
]
```

This is when the loop exits and the agent returns the answer.


# Exercises

### :pencil2: Deploy the PolyAI System on Your EC2

PolyAI is a multi-service application: a `frontend` chat interface where you can upload images and ask questions about them, an LangChain `agent` that calls the `yolo` service you already built.

In this exercise you should deploy the whole system on your EC2.

#### Important implementation notes

- Use the same EC2 instance you used for the YOLO service. All services (`yolo`, `agent`, and `frontend`) should be run as Linux services.

- If you want, you can work **manually** on your dev instance, but the for prod instance, the `frontend` and `agent` (along with the existed `yolo`) services should be deployed **automatically, using your existed CD workflow**. For that, create a feature branch from `main` and modify your `.github/workflows/deploy.yml` workflow to deploy the `frontend` and `agent` services in addition to the `yolo` service. Then create a PR from your feature branch to `main` and merge it. If you've done everything correctly, the workflow should automatically deploy all three services on your prod EC2 instance.

- Better for your frontend app to be reachable at `<your-name>-dev.fursa.click:3000` instead of using the instance IP address.

- Don't forget to open required ports in your EC2 security group.

- For any required code changes, you must work according to our Git workflow: create a new branch from `main`, make your changes, merge to dev to test it there, create a PR to `main`. 

- To setup the frontend service locally: 

```bash
cd services/frontend
npm install   # only needed the first time
npm run dev
```

### :pencil2: Guard Against Infinite Loops

The current `run_agent` loop has no exit condition other than the model stopping tool calls. In theory, a confused model could call tools forever.

Add a `max_iterations` guard:

```python
def run_agent(history: list, max_iterations: int = 10) -> str:
    # your agentic loop code here
```

You can **manually** test it (in dev env only of course) by temporarily lowering `max_iterations` to `1` and sending a question that requires a tool call.

### :pencil2: Structured output

It's important to work with **validated**, **structured** data - in API responses, in service-to-service communication, and especially with LLMs, where the model can return an unstructured text reponse. 

**Pydantic** is a Python library that solves this. You define a schema as a Python class; Pydantic validates every value against it **at runtime**. FastAPI and LangChain both understand Pydantic natively - FastAPI uses it to type your HTTP responses, LangChain uses it to force the LLM to return valid JSON. [Python Docs](https://docs.pydantic.dev/latest/), visit there at your free time. 

Your task is to define **Pydantic models** for the below two outputs and make sure they are actually used (not just defined).

#### YOLO `/predict` response (`services/yolo/app.py`)

```json
{
 "prediction_uid": "a1b2c3...", 
 "detection_count": 3,
 "labels": ["person", "dog", "cat"],
 "time_took": "1.23"
}
```

> [!NOTE]
> Feel free to add any additional fields according to your YOLO service implementation.



#### Agent `/chat` response (`services/agent/app.py`)

```json
{
  "response": "I found 2 objects in the image.",
  "prediction_id": "a1b2c3...",
  "annotated_image": "<base64-string or null>",
  "agent_loop_time_s": 1.84,
  "iterations": 2,
  "tools_called": ["detect_objects"],
  "context_limit_exceeded": false
}
```

Some of these values (e.g. `annotated_image`, `prediction_id`) don't come from the LLM - you need to add them yourself as part of your agentic loop. Obviously, some of the values are optional.


### :pencil2: Return the Annotated Image

Right now the agent only responds with text. But the YOLO service can also return the **predicted image** (the original photo with bounding boxes)

Make the agent include the annotated image in its response, either always after a detection (simple), or only when the user explicitly asks for it (a bit more interesting).

#### Important implementation notes

- You guess right, you must follow the Git workflow of our course - create a new feature branch for this feature. 

- You will need to make changes in both the `agent` and the `frontend` services. As the `frontend` service is Next.js/TypeScript (out of the course scope), use AI to navigate and modify it. We strongly recommend you to use "Ask mode" first, let it to explain the relevant changes. Make sure you understand the changes. We recommend install the [official Next.js agent skills](https://github.com/vercel-labs/next-skills). 


### :pencil2: Model profiles

Model profiles are dictionaries of supported features for each model. For example, a profile for a model might look like this:

```python
model = init_chat_model("openai:gpt-5.4-mini")

print(model.profile)

# Output:
# {
#   "max_input_tokens": 400000,
#   "image_inputs": True,
#   "reasoning_output": True,
#   "tool_calling": True,
# }
```

Much of the model profile data is powered by the [models.dev](https://github.com/sst/models.dev) project, an open source initiative that provides model capability data. 

1. Use model profile to check that your selected model supports the features you need (structured output, tool calling) and raise an error if it doesn't.

2. Model profile has an important information about max input tokens. It's important to check this before sending large inputs to the model.

    You could try to count tokens *before* sending, but that requires the model's exact tokenizer - which is heavy, provider-specific, and sometimes not public. Instead, you can read usage metadata from the response after calling the LLM:

    ```python
    response = llm.invoke("Explain Docker in one paragraph")
    print(response.usage_metadata)
    # {'input_tokens': 12, 'output_tokens': 118, 'total_tokens': 130}
    ```

    Compare `input_tokens` against `model.profile["max_input_tokens"]` to detect when you're approaching the limit.

    Add a `tokens_used` field to your `/chat` endpoint response:

    ```json
    {
    "response": "There are 2 people in the image.",
    "tokens_used": { "input": 312, "output": 22, "total": 334 }
    }
    ```


### :pencil2: LLM API rate limits

Many LLM providers impose a limit on the number of request that can be made in a given time period.

Please carefully review [Antrhopic's rate limits](https://platform.claude.com/docs/en/api/rate-limits) and make sure you understand them. 

As seen, if you exceed the rate limit, the API will return a `429 Too Many Requests` error.

LangChain allows you to pass `rate_limiter` property to the `init_chat_model()` function. 

Please [read the docs](https://docs.langchain.com/oss/python/langchain/models#rate-limiting) and implement the `InMemoryRateLimiter` in your agent. Choose realistic values that fit all the models you use in your agent.


### :pencil2: Agent API and agentic loop testing

Write two types of tests:

1. API test for the agent endpoints (`/chat`, `/health`) - use FastAPI's `TestClient`. You can mock the entier agentic loop (`run_agent()`) to return a pre-defined response, so you don't need to call the LLM or the YOLO service. This is a unit test for the **API layer** only.

2. Unit test for `run_agent()` - follow the [LangChain unit testing docs](https://docs.langchain.com/oss/javascript/langchain/test/unit-testing) to mock the LLM and tool calls. Use `langchain_core.messages` fake responses so tests run without hitting any real API.

3. Integrate your agent tests into the CI workflow. 

# AI Agents with LangGraph

In the previous tutorial you built a working agentic loop. As the task grows more complex, cracks appear.

### Hallucination

The agent responds *"I blurred the person in the image"* - but no tool was called. The model just said it did the work.

Or worse: it *did* call `blur_image` - but on the whole image, without bounding box data, because it skipped `detect_objects`. The user asked to blur a specific person; the agent blurred everything.

The natural fix is to add rules to the system prompt:

```
When the user refers to a specific object, call detect_objects first.
Only call blur_image with bounding box coordinates from a prior detection.
```

The agent still gets it wrong. These are just words. **You cannot enforce a workflow through a system prompt.**

### Conversation state

- Your agent crashes mid-task. State lives in Python variables - it's gone. Everything reruns from scratch.

- A user sends: *"Actually, don't blur anyone."*

  The blur is already applied and the original image is gone from context. The user has to resend it and re-specify every operation they still want. You've hit this in the PolyAI stack: tweak one filter, rebuild the whole request.

- A user asks: *"Before removing that person, show me a preview."*

  A `while` loop runs to completion or it doesn't. It can't pause and wait for a human - a graph can.

- *"Blur every child in this image except the one wearing red."*

  In a chain, the LLM must figure out the entire sequence through tool calls alone. Every complex request becomes a prompt engineering problem.


## The Transition

All of these problems share a root cause: **the LLM is responsible for controlling execution.**

The model looks at the conversation history and guesses the right next step. Most of the time it guesses correctly - but "most of the time" is not a guarantee.

LangGraph flips this. You define the structure. The LLM decides *what* to do. The graph decides *how execution flows*.

Detection must happen before filtering? Make it a graph edge - the LLM can't reach the filter node without passing through detection first. The model no longer needs to "remember" the rule; it's physically unreachable to violate it.

Two kinds of requests hit the PolyAI image pipeline:

- **Whole-image ops** - "rotate 90°", "flip horizontally". No detection needed.
- **Object-specific ops** - "blur the person", "crop the dog". Require bounding boxes from YOLO first.

In a chain, the LLM decides freely. Nothing stops it from calling `blur_image` on a "blur the person" request without ever running `detect_objects` - and the filter silently applies to the whole image.

```mermaid
flowchart LR
    LLM -->|"rotate_image - whole image, fine"| MCP
    LLM -->|"blur_image - 'blur the person', no bbox!"| MCP
    LLM -->|"detect_objects"| YOLO
```



## Thinking in LangGraph

LangGraph models an agent as a **stateful directed graph**. Building one always follows five steps.

Your product team has given you these requirements for the PolyAI vision assistant:

- Accept an image from the user
- Answer questions about image content ("how many people are in this image?")
- Apply filters to the image (whole or object-specific) - blur, rotate, flip, crop, add noise
- Support multi-step edits in a single conversation ("now rotate it 90°")
- Allow the user to undo or change a filter without resending the image
- Ask for confirmation before applying destructive operations

### Step 1: Map Your Workflow as Discrete Steps

Identify the distinct operations in your process. Each becomes a **node** - a function that does one thing. Sketch how they connect.

For the PolyAI vision agent:

```mermaid
flowchart TD
    START([START]) --> agent

    agent[agent\nLLM decision-making] --> route{route_after_agent}

    route -->|detect| detection[run_detection\nYOLO service]
    route -->|filter| img_proc[run_img_proc\nMCP server]
    route -->|done| END([END])

    detection --> agent
    img_proc  --> agent
```

Some nodes always go to the same next node (static edges). Others decide based on state (conditional edges). The router can inspect `state["detections"]` to decide which path to take - that logic lives in your code, not in a prompt.

### Step 2: Identify What Each Step Needs to Do

For each node, ask: what kind of operation is this?

- **LLM step** - needs to understand, reason, or generate text
- **Data step** - needs to fetch from an external service (YOLO, a database)
- **Action step** - performs a real-world action (apply a filter, write to disk)
- **Human input step** - needs to pause and wait for a person

This tells you how to implement it and handle failures: LLM calls may need retries, action steps shouldn't be cached, human input steps pause indefinitely.

### Step 3: Design Your State

State is the shared notebook all nodes read from and write to. Every node receives it, does work, and returns updates.

```python
from typing import Annotated, Optional
from typing_extensions import TypedDict
from langgraph.graph.message import add_messages
import operator

class VisionState(TypedDict):
    messages:        Annotated[list, add_messages]  # full conversation history
    image_key:       Optional[str]                  # S3 key of the original image
    detections:      Optional[dict]                 # YOLO output - never needs re-running
    processed_keys:  Annotated[list, operator.add]  # S3 keys of each processed version, newest last
    tools_called:    Annotated[list, operator.add]  # audit trail
```


### Step 4: Build Your Nodes

A node is a Python function: takes state, returns a partial update.

```python
from langchain_core.messages import ToolMessage
import json

def agent_node(state: VisionState) -> dict:
    response = llm_with_tools.invoke(state["messages"])
    return {"messages": [response]}

def run_detection_node(state: VisionState) -> dict:
    last_message = state["messages"][-1]
    results = []
    detections = None

    for tc in last_message.tool_calls:
        if tc["name"] == "detect_objects":
            raw = detect_objects.invoke(tc)
            results.append(ToolMessage(content=str(raw), tool_call_id=tc["id"]))
            detections = json.loads(raw)

    return {
        "messages":     results,
        "detections":   detections,
        "tools_called": ["detect_objects"],
    }
```

Within a single run, state flows node-to-node in memory. To survive a process restart — so a crashed agent can resume here instead of re-running YOLO — you need a **checkpointer** to persist state to disk. 

## Persistence

By default each `app.invoke()` is stateless — the graph starts fresh. Attach a checkpointer and every call with the same `thread_id` shares history.

```bash
pip install langgraph-checkpoint-sqlite
```

```python
from langgraph.checkpoint.sqlite import SqliteSaver

checkpointer = SqliteSaver.from_conn_string("agent_memory.db")
app = graph.compile(checkpointer=checkpointer)

# thread_id ties all turns of one conversation together
config = {"configurable": {"thread_id": "user-42"}}

# Turn 1 — upload image to S3, store the key, send first request
import boto3
s3 = boto3.client("s3")
s3.upload_file("beatles.jpeg", "my-bucket", "images/original.jpg")

result = app.invoke(
    {
        "messages":       [{"role": "user", "content": "Blur all the people. (image_key: images/original.jpg)"}],
        "image_key":      "images/original.jpg",
        "processed_keys": [],
    },
    config=config,
)
print(result["messages"][-1].content)

# Turn 2 — no need to resend the image; the checkpointer replays the full state
result = app.invoke(
    {"messages": [{"role": "user", "content": "Now rotate it 90°"}]},
    config=config,
)
print(result["messages"][-1].content)
```

The first `invoke` call passes the full initial state. Every subsequent call in the same thread only needs the new message — the checkpointer reloads the full saved state and merges your new message in using the `add_messages` reducer.

You never reconstruct chat history. You never resend the image. Everything in state — `image_key`, `detections`, `processed_keys`, all past messages — is already there.

## Putting It Together

Full working agent. The system prompt lives inside `agent_node` — the `/chat` endpoint only ever sends the current user message.

```python
import base64
import json
import operator
import requests
import uuid
from contextlib import asynccontextmanager
from typing import Annotated, Optional
from typing_extensions import TypedDict

import boto3
from fastapi import FastAPI, Form, HTTPException, UploadFile
from langchain.chat_models import init_chat_model
from langchain_core.messages import SystemMessage, ToolMessage
from langchain_core.tools import tool
from langchain_mcp_adapters.client import MultiServerMCPClient
from langgraph.checkpoint.sqlite import SqliteSaver
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages

S3_BUCKET  = "my-polyai-bucket"
s3_client  = boto3.client("s3")


class VisionState(TypedDict):
    messages:       Annotated[list, add_messages]
    image_key:      Optional[str]
    detections:     Optional[dict]
    processed_keys: Annotated[list, operator.add]  # one S3 key per processed version
    tools_called:   Annotated[list, operator.add]


@tool
def detect_objects(image_key: str) -> str:
    """Detect objects in the image stored at the given S3 key.
    Returns JSON with labels, bounding boxes, and confidence scores."""
    return requests.post(
        "http://localhost:8080/predict",
        json={"image_key": image_key},
    ).text


def _is_object_specific(tc: dict) -> bool:
    return any(k in tc.get("args", {}) for k in ("x1", "y1", "x2", "y2", "bbox"))

def route_after_agent(state: VisionState) -> str:
    last = state["messages"][-1]
    if not getattr(last, "tool_calls", None):
        return END
    requested = {tc["name"] for tc in last.tool_calls}
    if "detect_objects" in requested:
        return "run_detection"
    if requested - {"detect_objects"}:
        if any(_is_object_specific(tc) for tc in last.tool_calls) and not state.get("detections"):
            return "run_detection"
        return "run_img_proc"
    return END


SYSTEM_PROMPT = SystemMessage(content=(
    "You are a vision assistant."
))

async def build_graph():
    client         = MultiServerMCPClient({"img-proc": {"url": "http://localhost:9000/mcp", "transport": "http"}})
    mcp_tools      = await client.get_tools()
    all_tools      = [detect_objects] + mcp_tools
    tool_fn_map    = {t.name: t for t in all_tools}
    llm_with_tools = init_chat_model("openai:gpt-4o-mini").bind_tools(all_tools)

    def agent_node(state):
        return {"messages": [llm_with_tools.invoke([SYSTEM_PROMPT] + state["messages"])]}

    def run_detection_node(state):
        last, results, detections = state["messages"][-1], [], None
        for tc in last.tool_calls:
            if tc["name"] == "detect_objects":
                raw = detect_objects.invoke(tc)
                results.append(ToolMessage(content=raw, tool_call_id=tc["id"]))
                try: detections = json.loads(raw)
                except json.JSONDecodeError: detections = {"raw": raw}
        return {"messages": results, "detections": detections, "tools_called": ["detect_objects"]}

    def run_img_proc_node(state):
        last, results, new_key, called = state["messages"][-1], [], None, []
        # Fetch the current image from S3 (latest processed version, or original)
        current_key = state["processed_keys"][-1] if state["processed_keys"] else state["image_key"]
        img_bytes = s3_client.get_object(Bucket=S3_BUCKET, Key=current_key)["Body"].read()
        img_b64   = base64.b64encode(img_bytes).decode()
        for tc in last.tool_calls:
            if fn := tool_fn_map.get(tc["name"]):
                tc["args"]["image_b64"] = img_b64   # MCP tools expect image_b64
                result_b64 = fn.invoke(tc)
                # Upload result back to S3
                new_key = f"processed/{tc['name']}_{len(state['processed_keys'])}.png"
                s3_client.put_object(Bucket=S3_BUCKET, Key=new_key, Body=base64.b64decode(result_b64))
                results.append(ToolMessage(content=f"Done. Result stored at {new_key}", tool_call_id=tc["id"]))
                called.append(tc["name"])
        update = {"messages": results, "tools_called": called}
        if new_key:
            update["processed_keys"] = [new_key]
        return update

    g = StateGraph(VisionState)
    g.add_node("agent",         agent_node)
    g.add_node("run_detection", run_detection_node)
    g.add_node("run_img_proc",  run_img_proc_node)
    g.add_edge(START, "agent")
    g.add_conditional_edges("agent", route_after_agent)
    g.add_edge("run_detection", "agent")
    g.add_edge("run_img_proc",  "agent")
    return g.compile(checkpointer=SqliteSaver.from_conn_string("agent.db"))

agent_app = None

@asynccontextmanager
async def lifespan(app: FastAPI):
    global agent_app
    agent_app = await build_graph()
    yield

api = FastAPI(lifespan=lifespan)

@api.post("/chat")
async def chat(
    message:   str        = Form(...),
    image:     UploadFile = None,
    thread_id: str        = Form(None),
):
    if image:
        # A new image always starts a fresh conversation on a new thread.
        new_thread_id = str(uuid.uuid4())
        img_key = f"uploads/{new_thread_id}/{image.filename}"
        s3_client.put_object(Bucket=S3_BUCKET, Key=img_key, Body=await image.read())
        state = {
            "messages":       [{"role": "user", "content": f"{message} (image_key: {img_key})"}],
            "image_key":      img_key,
            "detections":     None,
            "processed_keys": [],
            "tools_called":   [],
        }
    else:
        # Follow-up turn (text only) — keep everything that is already in state.
        if not thread_id:
            raise HTTPException(status_code=400, detail="thread_id is required when no image is provided")
        new_thread_id = thread_id
        state = {"messages": [{"role": "user", "content": message}]}

    config = {"configurable": {"thread_id": new_thread_id}}
    result = await agent_app.ainvoke(state, config=config)
    return {
        "answer":       result["messages"][-1].content,
        "thread_id":    new_thread_id,   # client must echo this back on follow-up turns
        "tools_called": result["tools_called"],
    }
```


## Exercises

### :pencil2: Migrate the Agent Service

Use the [Superpowers brainstorming skill](https://github.com/obra/superpowers) to spec and plan the migration of `services/agent/app.py` from the manual `run_agent` loop to LangGraph, then use the [writing-plans skill](https://github.com/obra/superpowers) to produce a step-by-step implementation plan before touching any code.

Integrate [Langraph docs mcp](https://docs.langchain.com/use-these-docs) in your `.vscode/mcp.json` to help your coding agent implement the plan properly.


