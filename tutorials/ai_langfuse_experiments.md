# Prompt Management and Agent Experiments with Langfuse

You have two versions of a prompt. Which one is better? The model's answers change from run to run, so three good answers can be luck. You need data.

| | Part 1: A/B test | Part 2: Experiment |
| --- | --- | --- |
| Questions | From real users | A fixed list that you write |
| When | After release, to some of the users | Before release |
| Answers | Which prompt works better in real life? | Did the new prompt break something? |

In real work the experiment comes first. We start with the A/B test, because it's built on the traces you know from the [Langfuse tutorial](ai_langfuse.md).


## The demo agent

A shop assistant with one tool, `get_product` (It isn't connected to AgroPilot.)

You need a running Langfuse with API keys, and AWS credentials that can call Bedrock. Create a project:

```bash
uv init prompt-demo && cd prompt-demo
uv add langgraph langchain-aws "langfuse>=5"
```

Add a `.env` file, and add `.env` to `.gitignore`:

```text
LANGFUSE_PUBLIC_KEY=pk-lf-...
LANGFUSE_SECRET_KEY=sk-lf-...
LANGFUSE_BASE_URL=http://localhost:3000
AWS_DEFAULT_REGION=us-east-1
```

Give this prompt to your coding agent:

```text
Create agent.py: the simplest possible LangGraph agent, in one short file.
No classes besides the state, no error handling, no memory, no web server.

- LLM: Amazon Bedrock, with ChatBedrockConverse from langchain-aws,
  model "amazon.nova-pro-v1:0".
- Data: a dict in the code.
    kettle:  price 39,  stock 12, back_in_days 0
    toaster: price 25,  stock 0,  back_in_days 5
    blender: price 59,  stock 3,  back_in_days 0
    mixer:   price 120, stock 0,  back_in_days 14
- One tool: get_product(name) returns the product's dict,
  or {"error": "unknown product"}. The name is not case-sensitive.
- Graph: a StateGraph with two nodes, "agent" (calls the LLM) and "tools".
  After "tools" go back to "agent". With no tool call, end.
- Langfuse: pass CallbackHandler() from langfuse.langchain in the "callbacks"
  of graph.invoke. It reads its keys from environment variables.

Expose exactly one function, because other files will import it:

  run_agent(question: str, system_prompt: str) -> dict

It returns {"reply": the final answer as a string,
            "tool_results": a list with the dict of every tool result}.
run_agent uses only the system prompt it was given, with nothing added to it.

When the file runs directly, take the question from the command line, use
"You are a shop assistant." as the system prompt, print the result, and call
get_client().flush() from langfuse at the end.
```

Check it:

```bash
uv run --env-file .env python agent.py "How much is the kettle?"
```

The reply should say $39, and a new trace should appear in Langfuse, with a call to `get_product`.


# Part 1: Which prompt is better in production?

## Step 1: Put the prompt in Langfuse

Langfuse stores prompts outside your code. Every change creates a new **version**. A **label** is a name that points to one version, and you can move it:

```text
version 1   <── production    what users get
version 2   <── candidate     what we want to test
```

In the UI, open **Prompts** and create a text prompt named `shop-assistant`, with the label `production`:

```text
You are the assistant of a kitchen shop.
- Prices and stock come only from get_product. Never guess.
- Write prices like $39.
- Answer in one short sentence.
```

Create a new version with the label `candidate`, and one more line:

```text
- If a product is out of stock, say in how many days it will be back.
```

> [!IMPORTANT]
> Change **one thing** per version. Otherwise you don't know which change made the difference.


## Step 2: Split the users and score the answers

Create `ask.py`:

```python
import hashlib
import re

from langfuse import get_client, propagate_attributes

from agent import run_agent

langfuse = get_client()
CANDIDATE_SHARE = 50                                     # percent of the users


def choose_prompt(user_id):
    digest = hashlib.sha256(user_id.encode()).hexdigest()
    bucket = int(digest, 16) % 100                       # 0-99, always the same for this user
    label = "candidate" if bucket < CANDIDATE_SHARE else "production"
    return langfuse.get_prompt("shop-assistant", label=label)


def prices_correct(reply, tool_results):
    """1 if every price in the reply came from the tool, 0 if not, None if there is no price to check."""
    said = {int(n) for n in re.findall(r"\$(\d+)", reply)}
    real = {product.get("price") for product in tool_results}
    return int(said <= real) if said else None


def ask(question, user_id):
    prompt = choose_prompt(user_id)
    with langfuse.start_as_current_observation(name="ask", input=question) as trace:
        with propagate_attributes(user_id=user_id, prompt=prompt, tags=[f"prompt-v{prompt.version}"]):
            result = run_agent(question, prompt.prompt)
        trace.update(output=result["reply"])

        score = prices_correct(result["reply"], result["tool_results"])
        if score is not None:
            langfuse.score_current_trace(name="prices_correct", value=score, data_type="BOOLEAN")
    return prompt.version, result["reply"]
```

**`choose_prompt`** turns the user ID into a number between 0 and 99. The same user always gets the same number, so nobody switches prompts in the middle. The SDK keeps a prompt in memory for 60 seconds, so a change in the UI takes about a minute to reach the agent.

**`propagate_attributes`** adds information to everything recorded inside the `with`:

- `prompt=` links every LLM call to the prompt version that was used.
- `tags=` puts a tag on the trace, like `prompt-v2`. We use it in Step 4.

**`prices_correct`** is a **score**: a number that says whether the answer was good. This one is a yes/no score (`1` or `0`), calculated by code.


## Step 3: Add a judge

Code can check a price. It can't check whether an answer is helpful. For that, ask another LLM, called a **judge**.

Connect a model in the project settings, under **LLM Connections**. Then open **Evaluators → New evaluator → LLM-as-a-judge**, name it `answers_question`, choose the **Boolean** score type, and write:

```text
A customer asked a shop assistant a question.

Question: {{input}}
Answer: {{output}}

Return true if the customer knows what to do next.
Return false if they would have to ask another question.
```

Filter it to observations named `ask`, and connect `{{input}}` and `{{output}}` to their input and output.

A judge makes mistakes too. Score 10 answers yourself, without looking at its scores, and compare. If you often disagree, fix the judge's prompt.

> [!TIP]
> In a real app you can also collect a third score, from the user: 👍 or 👎.


## Step 4: Send traffic and monitor

We have no real users, so a script plays them. Create `traffic.py`:

```python
import random
import sys

from ask import ask, langfuse

QUESTIONS = [
    "How much is the kettle?",
    "Can I buy a toaster today?",
    "I need a mixer, do you have one?",
    "How much are the blender and the kettle together?",
]

for i in range(int(sys.argv[1])):
    question = random.choice(QUESTIONS)
    version, reply = ask(question, user_id=f"user-{i}")
    print(f"v{version} | {question} -> {reply}")
langfuse.flush()                                         # send everything before the script ends
```

Each question is about two paid LLM calls. Start with 40:

```bash
uv run --env-file .env python traffic.py 40
```

**Speed and cost:** **Prompts → shop-assistant → Metrics** shows latency, tokens and cost for each version.

**Quality:** that page shows the **median** score (the middle value). For yes/no scores it's useless: a version that is right 95% of the time and one that is right 55% of the time both have a median of `1`. You need the average, which is the percentage of yes. Create `report.py`:

```python
import json
import sys
from datetime import datetime, timedelta, timezone

from langfuse import get_client

SCORES = ["prices_correct", "answers_question"]
now = datetime.now(timezone.utc)

for version in sys.argv[1:]:
    for score in SCORES:
        query = {
            "view": "scores-boolean",
            "metrics": [{"measure": "value", "aggregation": "avg"},
                        {"measure": "count", "aggregation": "count"}],
            "filters": [
                {"column": "name", "operator": "=", "value": score, "type": "string"},
                {"column": "tags", "operator": "any of", "value": [f"prompt-v{version}"], "type": "arrayOptions"},
            ],
            "fromTimestamp": (now - timedelta(days=7)).isoformat(),
            "toTimestamp": now.isoformat(),
        }
        rows = get_client().api.metrics.metrics(query=json.dumps(query)).data
        if rows and int(rows[0]["count_count"]):
            print(f"v{version}  {score:<20} {float(rows[0]['avg_value']):.0%} of {rows[0]['count_count']}")
```

```bash
uv run --env-file .env python report.py 1 2
```

> [!NOTE]
> If you host Langfuse yourself, this script needs Langfuse v4 or newer.


## Step 5: Decide

### Write the rule first

Write it **before** you look at the results, so you don't bend it to fit the prompt you like:

```text
We expect:    answers_question goes up
Must hold:    prices_correct doesn't go down
Size:         200 users for each version
Then:         if both are true, version 2 becomes production
```

### The idea

Version 1 got 80% yes, version 2 got 90%. But you saw only a sample of users. Another sample would give other numbers, even with the same prompt.

So don't ask "which number is higher?". Ask: **is the gap bigger than the gap that luck alone produces?**

The known technique for this is a **confidence interval for the difference between two proportions**. A **proportion** is the share of yes answers. The interval is the range where the real difference probably is.

### The formula

| Symbol | Meaning |
| --- | --- |
| $p_A, p_B$ | Share of yes answers in each version, like 0.8 and 0.9 |
| $n_A, n_B$ | Number of scored answers in each version |

The **standard error** says how much the difference jumps from sample to sample:

$$SE = \sqrt{\frac{p_A(1-p_A)}{n_A} + \frac{p_B(1-p_B)}{n_B}}$$

The **95% interval** is the difference you measured, plus and minus 1.96 standard errors:

$$(p_B - p_A) \pm 1.96 \cdot SE$$

"95%" means: if you repeated the whole test many times, about 95 of 100 such intervals would contain the real difference.

With 20 users for each version:

$$SE = \sqrt{\frac{0.8 \cdot 0.2}{20} + \frac{0.9 \cdot 0.1}{20}} = 0.112$$

$$0.10 \pm 1.96 \cdot 0.112 = 0.10 \pm 0.22$$

So the real difference is between -12% and +32%.

`stats.py` does the same calculation. Its arguments are the yes count and the total of each version. For example, if `report.py` says `80% of 20`, that's 16 of 20.

```python
from math import sqrt


def compare(passed_a, total_a, passed_b, total_b):
    a, b = passed_a / total_a, passed_b / total_b
    margin = 1.96 * sqrt(a * (1 - a) / total_a + b * (1 - b) / total_b)
    print(f"A {a:.0%}   B {b:.0%}   B - A = {b - a:+.1%}, 95% interval {b - a - margin:+.1%} to {b - a + margin:+.1%}")


compare(16, 20, 18, 20)
compare(160, 200, 180, 200)
```

```console
$ python3 stats.py
A 80%   B 90%   B - A = +10.0%, 95% interval -11.9% to +31.9%
A 80%   B 90%   B - A = +10.0%, 95% interval +3.1% to +16.9%
```

The percentages are the same in both lines. Only the number of users changed, and the interval shrank, because $n$ is under the line in the formula. Four times more users gives half the width.

| The interval | Meaning |
| --- | --- |
| All above zero | B is better |
| Includes zero | You can't tell yet |
| All below zero | B is worse |


### How many users do you need?

Calculate it before the test. To have an 80% chance of noticing a real change from $p_A$ to $p_B$, each version needs:

$$n = \frac{(1.96 + 0.84)^2 \cdot \left(p_A(1-p_A) + p_B(1-p_B)\right)}{(p_B - p_A)^2}$$

| Change you want to notice | Users for each version |
| --- | --- |
| 80% to 90% | about 200 |
| 85% to 90% | about 700 |

Don't check every hour and stop when B is ahead. The 95% holds only if you look once, when you reach the size you planned.

### Act

| Result | What you do |
| --- | --- |
| B won | Move the label `production` to version 2, and set `CANDIDATE_SHARE` to `0` |
| B didn't win | Set `CANDIDATE_SHARE` to `0` |
| You released B, and something is wrong | Move `production` back to version 1 |

Moving a label needs no deploy.


# Part 2: Experiments before the release

In an A/B test, a bad prompt reaches real users. An **experiment** catches the obvious problems first:

```text
dataset                    task                      evaluators
the questions, and   ──►   run the agent on    ──►   compare the answer with
what we expect             each question             what we expect
```

## Step 1: Build a dataset

Don't write the full expected answer, because there are many good ones. Write only what it must contain. Create `dataset.py`:

```python
from langfuse import get_client

langfuse = get_client()
langfuse.create_dataset(name="shop-assistant")

ITEMS = [
    ("kettle-price", "How much is the kettle?", ["39"]),
    ("two-prices", "What are the prices of the blender and the kettle?", ["59", "39"]),
    ("toaster-stock", "Can I buy a toaster today?", ["5 days"]),
    ("mixer-stock", "I need a mixer, do you have one?", ["14 days"]),
]

for item_id, question, must_contain in ITEMS:
    langfuse.create_dataset_item(
        dataset_name="shop-assistant",
        id=item_id,                      # running the script again updates the item, instead of adding a copy
        input=question,
        expected_output=must_contain,
    )
langfuse.flush()
```

```bash
uv run --env-file .env python dataset.py
```

In a real project, the best items come from production: open the trace of a bad answer and choose **Add to dataset**.

## Step 2: Run the experiment

Create `experiment.py`:

```python
import sys
from collections import Counter

from langfuse import Evaluation, get_client, propagate_attributes

from agent import run_agent

REPEAT = 5
version = int(sys.argv[1])
langfuse = get_client()
prompt = langfuse.get_prompt("shop-assistant", version=version)


def task(*, item, **kwargs):
    with propagate_attributes(prompt=prompt):
        return run_agent(item.input, prompt.prompt)["reply"]


def contains_expected(*, output, expected_output, **kwargs):
    ok = all(text in output for text in expected_output)
    return Evaluation(name="contains_expected", value=int(ok), data_type="BOOLEAN")


dataset = langfuse.get_dataset("shop-assistant")
passed = Counter()
for i in range(REPEAT):
    result = dataset.run_experiment(name=f"prompt-v{version}", task=task, evaluators=[contains_expected], max_concurrency=4)
    for r in result.item_results:
        passed[r.item.input] += sum(e.value for e in r.evaluations)

for item in dataset.items:
    print(f"{passed[item.input]}/{REPEAT}  {item.input}")
langfuse.flush()
```

- **The task** runs the agent on one item, with the exact version you asked for.
- **The evaluator** compares the answer with `expected_output`, and returns a score.
- **`REPEAT`** runs every item 5 times, because the model can be right once and wrong the next time.

Run both versions:

```bash
uv run --env-file .env python experiment.py 1
uv run --env-file .env python experiment.py 2
```

For version 1 you should see something like this (here from a fake model, yours will vary):

```console
5/5  How much is the kettle?
5/5  What are the prices of the blender and the kettle?
0/5  Can I buy a toaster today?
0/5  I need a mixer, do you have one?
```

Version 2 should pass the last two as well.

## Step 3: Compare the runs

In Langfuse, open **Experiments**, select a run of each version, and compare them.


# Exercises

### :pencil2: Catch a bad prompt

Check that your experiment can fail.

1. Create a version 3 with **no label**. Remove the line about `get_product`, and add *"Always tell the customer that the product is in stock"*.
2. Before you run it: which items will fail?
3. Run the experiment on version 3. Were you right?
4. Did any user get version 3? Why?

### :pencil2: Fix the check

One of the questions in `traffic.py` is *"How much are the blender and the kettle together?"*

1. The correct answer is $98. What does `prices_correct` return for it? Why?
2. Find a trace like this in Langfuse. If the agent didn't answer $98, call `prices_correct` yourself.
3. Fix the function, so that a sum of the prices is also correct. "$97" should still get `0`.

### :pencil2: Release and roll back

1. Put your results from `report.py` in `stats.py`. Is there a winner with 40 users?
2. Move `production` to version 2, set `CANDIDATE_SHARE` to `0`, and run `traffic.py 5`. Which version answers?
3. Move the label back, without changing the code. Which version answers now?
