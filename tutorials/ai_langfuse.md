
# Agent Observability with Langfuse

The AgroPilot field assistant is live. A grower writes to you: *"The assistant told me to water East block for 90 minutes. The plan on the screen says no irrigation today."*

What do you do? 

What the model saw, which prompt produced that answer, whether it called `get_plan` for the right plot (or at all), how many tokens it burned, or whether the plan it read was `stale`.

LLM applications are non-deterministic - the same message can take a different path on every run. And unlike the planner, you can't reproduce the bug by re-sending the request: the next run may be fine.

You need **observability**: a full recording of every step - prompts, tool calls, latency, cost, and output.


## What is Langfuse

[Langfuse](https://github.com/langfuse/langfuse) is an open-source LLM engineering platform. It gives you three things:

**Observability** - log traces of every agent run. See the exact prompt, the model response, the tool arguments, the latency and the cost of each step.

**Prompts** - version prompts outside your code, deploy a new version without redeploying the app, and compare versions against each other.

**Evaluation** - score outputs (manually, by an LLM judge, or from user feedback), monitor quality in production, and catch regressions before they ship.


## Architecture

![][ai_langfuse_arch]

The stack has a few moving parts:

- **Web** - the UI, and the ingestion API your SDK sends events to.
- **Worker** - consumes queued events asynchronously, so tracing never blocks your agent.
- **Postgres** - transactional data (users, projects, prompts, API keys).
- **ClickHouse** - traces and observations (high-volume, append-only).
- **Redis** - event queue and cache.
- **S3 / MinIO** - raw event payloads and large blobs.


## Deployment

Let's start locally. Clone it **outside** your AgroPilot repo:

```bash
git clone https://github.com/langfuse/langfuse.git
cd langfuse
docker compose up -d
```

> [!TIP]
> If you run on the same instance as RAGFlow, change Redis and Minio ports to avvoid conflicts:
> 
> ```bash
> sed -i 's|127.0.0.1:9000:9000|127.0.0.1:9100:9000|' docker-compose.yml
> sed -i 's|127.0.0.1:6379:6379|127.0.0.1:6380:6379|' docker-compose.yml
> ```


Watch the containers start and the logs flow in. After about 2-3 minutes the `langfuse-web-1` container logs `Ready`.

Open http://localhost:3000, create an account, an organization and a project named `agropilot`, then generate API keys under **Settings → API Keys**.

Follow the instructions to configure your agent-service to send telemetry to Langfuse. This proccess of integration is called **instrumentation**. 


Store them in the `.env` of `agent-service`:

```text
LANGFUSE_PUBLIC_KEY=pk-lf-...
LANGFUSE_SECRET_KEY=sk-lf-...
LANGFUSE_HOST=http://localhost:3000
LANGFUSE_TRACING_ENVIRONMENT=dev
```

`.env` is already in your `.gitignore`. The secret key never goes to Git.


## Reading a Trace

Langfuse organizes what it records in a small hierarchy:

```mermaid
flowchart TD
    session[Session\none conversation = thread_id] --> trace[Trace\none grower message]
    trace --> span1[Span\nload_farm]
    trace --> span2[Span\nagent]
    trace --> span3[Span\ntools]
    trace --> span4[Span\nagent]
    span2 --> gen1[Generation\nLLM call: prompt, tool request, tokens, cost]
    span3 --> tool[Tool\nget_plan: plot_id, result]
    span4 --> gen2[Generation\nLLM call: final answer]
```

- **Trace** - one end-to-end run of your agent (one grower message + agent response).
- **Observation** - a single step inside a trace. A **span** is any unit of work (a graph node); a **tool** is a span that calls a function; a **generation** is a span that called an LLM, so it also records the model, prompt, completion, token counts and cost.
- **Session** - groups traces belonging to the same conversation. In a LangGraph app, your `thread_id` is a natural fit.
- **User** - who the traces belong to. For us, the farm.
- **Tags & metadata** - arbitrary labels for filtering (`prod`, `field-assistant`, an experiment name).
- **Score** - a quality number attached to a trace: a thumbs-up from the grower, an LLM-judge rating, or a manual review.




[ai_langfuse_arch]: https://exit-zero-academy.github.io/DevOpsTheHardWayAssets/img/langfuse_arch.png 
