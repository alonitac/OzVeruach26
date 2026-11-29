# A chat that reads FAO-56

In [Task P2](../tasks/p2.md) the planner answers a grower with a number: water for 38 minutes, or don't water today. Every number comes from **FAO-56**, [FAO Irrigation and Drainage Paper 56](https://www.fao.org/4/x0490E/x0490e00.htm), chapters 5, 6, 8 and Annex 8. You researched those chapters, saved the findings, and turned them into a skill. The book was the source of truth. The model was not allowed to invent a Kc.

Support and the growers now ask questions the plan screen doesn't answer:

- "ET0 was 6 mm and the plan said don't water. What does the book say about when we irrigate?"
- "What mid-season Kc did you use for tomato, and where is it written?"
- "This plot is clay loam. Which of our emitters should it have?"

The first two have one allowed source: the same chapters of FAO-56. If the book doesn't say it, the chat doesn't say it. A fluent answer from the model's training is the failure they already spent P2 avoiding. Your `fao56.md` research file is a summary an agent wrote. The agronomists want the chat on the book itself, so a loose sentence in the summary can't become the answer.

The third question is not in the book. FAO-56 has never heard of DripNet PC. The answer is an AgroPilot asset: notes from the 2025 season that the company does not publish.

That chat is **retrieval augmented generation (RAG)**. You don't teach the model the book. At question time you look the relevant pages up and paste them into the prompt.

## The core idea

RAG has two phases: an **offline indexing** phase that runs when documents change, and an **online retrieval** phase that runs on every question.

### Phase 1: Indexing

You cannot paste FAO-56 into a prompt on every question. So you cut documents into **chunks**, convert each chunk into a **vector embedding**, and store the vectors in a **vector database** alongside a pointer back to the original text.

```mermaid
flowchart LR
    docs[("Documents<br/>FAO-56 HTML, internal notes")] --> parse[Parse to text]
    parse --> chunk["Chunk<br/>~200-500 tokens"]
    chunk --> embed[Embedding model]
    embed --> store[("Vector DB<br/>vector + text + metadata")]
```

An **embedding** is a fixed-length list of numbers that represents the *meaning* of a piece of text. Texts about similar topics land close together in that vector space, even when they share no words at all.

| Representation | Value |
|---|---|
| Text | "Irrigations should be applied before or at the moment when the readily available soil water is depleted." |
| Embedding (1536-dim float32) | `[0.041, 0.056, -0.018, -0.012, -0.020, ...]` |

"Closeness" is usually **cosine similarity**, the angle between two vectors:

$$\text{sim}(a, b) = \frac{a \cdot b}{\lVert a \rVert \lVert b \rVert}$$

A value near $1$ means "about the same thing", near $0$ means unrelated. This is why RAG can find that sentence when a grower asks "why no water today if it was hot?" The question and the sentence share almost no keywords.

### Phase 2: Retrieval and generation

At query time the *same* embedding model converts the question into a vector, the vector DB returns the top-k nearest chunks, and those chunks are pasted into the prompt as context.

```mermaid
flowchart LR
    q[User query] --> qembed[Embedding model]
    qembed --> search{{"Vector search<br/>top-k nearest"}}
    store[("Vector DB")] --> search
    search --> chunks[Retrieved chunks]
    q --> prompt
    chunks --> prompt["Augmented prompt<br/>context + question"]
    prompt --> llm[LLM]
    llm --> answer[Answer + citations]
```

The prompt the LLM actually receives looks roughly like this:

```text
Answer the question using ONLY the context below.
If the context does not contain the answer, say you don't know.
Name the document each claim comes from.

<context>
[chunk from fao56-ch8.html] ...RAW the readily available soil water...
[chunk from agropilot-emitters.md] ...on clay loam, fit dripnet-pc-1.6...
</context>

Question: which emitter do we fit on clay loam?
```

The model is reading the chunks in the prompt. Crop-water numbers have to come from a FAO-56 chunk. Emitter choice and set length have to come from an AgroPilot chunk. A question with no chunk has no answer.

> **The embedding model is a one-way commitment.** Documents and queries must be embedded by the *same* model, otherwise the vectors live in different spaces and similarity is meaningless. Changing the embedding model means re-embedding the entire corpus.

## Demo: RAG with RAGFlow

[RAGFlow](https://github.com/infiniflow/ragflow) is an open-source RAG engine with a Web UI. It runs the whole pipeline from the diagrams above: parsing (including tables), chunking, embedding, search and chat. You only bring a model provider.

You will index two kinds of files:

- the FAO-56 chapters the planner was built from (public, the source of truth for Kc, ETc, and the soil bucket)
- three short internal notes in [`agropilot-notes/`](agropilot-notes/) (AgroPilot only)

### Run RAGFlow with Docker Compose

You need a Linux server or a Windows laptop with at least 4 CPU cores, 16 GB of RAM free for Docker, and 50 GB disk. No GPU needed.

[Install Docker](https://docs.docker.com/get-started/get-docker/) by:

```bash
curl -fsSL https://get.docker.com | sudo sh
```

To allow runnign Docker without `sudo`: 

```bash
sudo usermod -aG docker $USER
```

Then log out (`exit`) and back in.

> [!NOTE]
> On Windows, Docker Desktop runs containers in a small Linux VM (WSL2), which by default gets only half of your laptop's RAM. On a 16 GB laptop that's not enough for RAGFlow.

**Step I: start RAGFlow.**

```bash
git clone https://github.com/infiniflow/ragflow.git
cd ragflow/docker
git checkout v1.0.0-rc2
docker compose -f docker-compose.yml up -d
```

Compose starts RAGFlow and the services it keeps data in: **MySQL** (users and settings), **Elasticsearch** (chunks, vectors and the keyword index), **MinIO** (the original files), and a queue and a cache.

**Step II: open it.** Wait a minute or two, then open `http://localhost` (or `http://<server-ip>` on a server) and sign up.

Troubleshooting:

- **Port 80 is taken** by something else on your machine: change `SVR_WEB_HTTP_PORT` in `docker/.env`, and open `http://localhost:<port>`.
- **The `es01` container keeps restarting**: Elasticsearch wants a Linux kernel setting. Run `sudo sysctl -w vm.max_map_count=262144` (on Windows, in PowerShell: `wsl -d docker-desktop -u root sysctl -w vm.max_map_count=262144`), and start again.

### Connect Bedrock

1. Click your avatar (top right) > **Settings** > **Model providers**.
2. Find **Bedrock** and add it:
    - **Auth mode**: API key
    - **Region**: `us-east-1`
    - **API key**: please generate one in the AWS console
3. Add two models:

    | Type | Model |
    |---|---|
    | Chat (LLM) | `amazon.nova-pro-v1:0` |
    | Embedding | `amazon.titan-embed-text-v2:0` |

4. Click **Set default models**, and pick both.

### Get the documents

Work in a new folder, outside the RAGFlow repo and outside AgroPilot. These files are for the chat, not for the planner.

```bash
mkdir -p ~/agropilot-rag && cd ~/agropilot-rag
base=https://www.fao.org/4/x0490E
curl -fsSL -o fao56-ch5.html  "$base/x0490e0a.htm"   # chapter 5, ETc
curl -fsSL -o fao56-ch6.html  "$base/x0490e0b.htm"   # chapter 6, single Kc, Table 12
curl -fsSL -o fao56-ch8.html  "$base/x0490e0e.htm"   # chapter 8, the soil bucket
curl -fsSL -o fao56-annex8.html "$base/x0490e0p.htm" # Annex 8, a worked irrigation schedule
```

The company notes are already in this repo, in [`agropilot-notes/`](../agropilot-notes/):

- [`agropilot-emitters.md`](../agropilot-notes/agropilot-emitters.md) — which DripNet PC emitter to fit, including the clay-loam trial
- [`agropilot-set-length.md`](../agropilot-notes/agropilot-set-length.md) — the 4-hour cap, dated 2025-11-01
- [`agropilot-bulletin-2026-03.md`](../agropilot-notes/agropilot-bulletin-2026-03.md) — tomato on loam drops to 3 hours from 2026-03-01

Upload those three files as they are. 

### Create a dataset and upload the documents

1. Go to **Dataset** > **Create dataset**, and name it `agropilot-agronomy`.
2. In its configuration, choose the Titan embedding model and the **General** chunking method. Keep the other defaults.
3. Upload the four `.html` files and the three `.md` files, and click **Parse**.

Chapter 6 can take a few minutes. Wait until every file shows a chunk count.

### Look at the chunks

Click a parsed document to see its chunks. This is exactly what the LLM will get as context, so it's worth a look.

- **General** chunking cuts the text at natural breaks (paragraphs, sentence ends) into pieces of about **Recommended chunk size** tokens (default 512). A token is about 4 characters.
- **Tables** are kept as tables (HTML).
- You can edit a chunk, turn it off, or add **keywords** to help it be found.
- RAGFlow has other chunking methods for specific formats, like Q&A, Table, Laws and Presentation.

Why chunk size matters:

- **Small chunks** are precise, but lose context. A chunk that only says "1.15" doesn't say which crop, which stage, or which table.
- **Big chunks** keep context, but their embedding mixes many topics, so they match every question a little and none of them well. They also fill the prompt. 

### Retrieval testing

Before building a chat, test the **retrieval alone**. In the dataset, open **Retrieval testing**, type a question, and see which chunks come back and their scores. No LLM is involved.

A RAG answer can go wrong in two places:

1. **Retrieval**: the right chunk wasn't found.
2. **Generation**: the right chunk was found, but the LLM misread it.

If the right chunk isn't retrieved, no prompt will fix the answer. Fix retrieval first. It's fast, it doesn't call the chat model, and you can see the chunks.

Try:

| Question | You should get |
|---|---|
| What is the mid-season Kc for tomato? | Chapter 6, Table 12: 1.15 |
| When should we irrigate so the crop is not stressed? | Chapter 8: before or when readily available water (RAW) is depleted |
| Which emitter do we fit on clay loam? | `agropilot-emitters.md`: `dripnet-pc-1.6`, about 400 hours |

Two settings control what comes back:

**Similarity threshold** (default 0.2): the minimum score a chunk needs to be returned, like a passing grade. If a question you know is answered in the documents returns nothing, lower it.

**Keyword similarity weight** (default 0.7): RAGFlow scores every chunk in two ways and mixes the scores:

- **Keyword score**: do the question's words appear in the chunk? Great for exact ids, like `dripnet-pc-1.6` or `RAW`.
- **Meaning score** (vector similarity): is the chunk about the same thing, even in different words? "Why no water on a hot day?" finds "readily available soil water is depleted".

Try it: search `dripnet-pc-1.6` with a keyword weight of 0.9, then 0.1, and compare the scores.


### Create a chat assistant

1. Go to **Chat** > **Create assistant**, name it `AgroPilot agronomy`, and select the `agropilot-agronomy` dataset.
2. Set the empty-response text to: `I don't know. That is not in the documents.`
3. Paste this as the assistant's system prompt:

```text
Answer using ONLY the retrieved chunks.
Name the document each claim comes from.
If the chunks do not contain the answer, say you don't know.
Crop water numbers (Kc, ETc, when to irrigate) come from FAO-56.
Emitter choice and set length come from AgroPilot's internal notes.
Do not use FAO-56 to choose an emitter.
```

4. Copy across the similarity threshold and the keyword weight you settled on in retrieval testing.

Ask: **How long may one set run for tomato on loam?**


Then ask: **What is the mid-season Kc for tomato?**


## Stop and clean

From the `ragflow/docker` directory run:

```bash
docker compose -f docker-compose.yml down -v
```

This stops RAGFlow and deletes its volumes: MySQL, Elasticsearch, MinIO, and the rest. The next start is empty. Without `-v`, Compose keeps that data and the next start picks up where you left off.
