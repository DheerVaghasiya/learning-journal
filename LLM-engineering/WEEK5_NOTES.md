# Week 5 — RAG: Building an Expert Knowledge Worker

Week 5 of the LLM Engineering course is about RAG — Retrieval-Augmented Generation. It's a five-day build-up: start with the dumbest possible version of the idea on Day 1, and by Day 5 end up with reranking, query rewriting, and a proper evaluation dashboard.

**Where things actually stand right now:** Days 1-3 are done. Day 4 is partially done — the core evaluation concepts (MRR, nDCG, LLM-as-judge) are covered, but the evaluation *dashboard* video and the chunking/embedding experiments haven't been watched yet. Day 5 hasn't been started. These notes are written to match that honestly — sections you've actually covered are written up in full; sections that are still ahead are clearly marked and kept lighter, more like a preview than a lesson already learned.

The running example the whole week uses is **Insurellm**, a fictional insurance tech company. The task: build an assistant that can answer any question about Insurellm's employees, products, contracts, and company info — accurately, and cheaply.

## What RAG actually is, before any code

An LLM only knows what it saw during training. It has never seen Insurellm's employee files, because they don't exist anywhere on the public internet. Ask `gpt-4.1-nano` "who is Avery Lancaster?" with no help, and it will either say it doesn't know, or — worse — confidently make something up.

RAG fixes this with a simple idea: **before** asking the LLM to answer, go find the specific pages of "the book" that are actually relevant to this question, and hand those pages to the LLM along with the question. It's the difference between a closed-book exam (answer from memory alone) and an open-book exam (you're handed the relevant textbook pages first). The LLM never has to "know" who Avery Lancaster is in advance — it just needs to be a good reader, and RAG's job is making sure the right page is open in front of it.

Two problems immediately show up once you try to build this:

1. **How do you find "the right page"** out of hundreds of documents, fast, for an arbitrary question?
2. **How do you know if it's actually working well?**

The whole week is really just: Day 1 gives the crudest possible answer to problem 1. Days 2-3 give a real answer to problem 1. Day 4 tackles problem 2. Day 5 goes back and makes problem 1's answer sharper still.

By the end of Day 3, the pipeline looks like this:

```mermaid
flowchart LR
    Q["Question"] --> E1["Embed the question"]
    KB["knowledge-base/*.md"] --> CH["Split into chunks"] --> E2["Embed each chunk"] --> VS[("Chroma\nvector store")]
    E1 -->|find nearest chunks| VS
    VS -->|top-k chunks| P["Build prompt:\nsystem prompt + context + question"]
    P --> LLM["LLM (gpt-4.1-nano)"]
    LLM --> A["Answer"]
```

---

## ✅ Day 1 — The naive, brute-force version

**Files:** `day1.ipynb`

Before touching embeddings or vector databases at all, Day 1 asks: what's the simplest thing that could possibly work? Answer: keyword matching.

### Loading the knowledge base into a dictionary

```python
knowledge = {}
filenames = glob.glob("knowledge-base/employees/*")
for filename in filenames:
    name = Path(filename).stem.split(' ')[-1]
    with open(filename, "r", encoding="utf-8") as f:
        knowledge[name.lower()] = f.read()
```

This reads every file in `knowledge-base/employees/`, takes the last word of the filename as a key (so `"Avery Lancaster.md"` becomes the key `"lancaster"`), and stores the whole file's text as the value. The same pattern runs again for `knowledge-base/products/`. End result: `knowledge` is one big dictionary — `{"lancaster": "...", "carllm": "...", ...}` — mapping a lowercase keyword to a whole document's text.

### Finding relevant context by checking which keywords appear in the question

```python
def get_relevant_context(message):
    text = ''.join(ch for ch in message if ch.isalpha() or ch.isspace())
    words = text.lower().split()
    return [knowledge[word] for word in words if word in knowledge]
```

This strips punctuation, lowercases everything, splits the question into words, and for every word that happens to be a key in the `knowledge` dictionary, includes that whole document. Ask "Who is Lancaster and what is carllm?" and it returns both the Lancaster employee doc and the Carllm product doc in full, because the words `"lancaster"` and `"carllm"` both exist as dictionary keys.

### Wiring it into a system prompt

```python
def additional_context(message):
    relevant_context = get_relevant_context(message)
    if not relevant_context:
        result = "There is no additional context relevant to the user's question."
    else:
        result = "The following additional context might be relevant in answering the user's question:\n\n"
        result += "\n\n".join(relevant_context)
    return result

def chat(message, history):
    system_message = SYSTEM_PREFIX + additional_context(message)
    messages = [{"role": "system", "content": system_message}] + history + [{"role": "user", "content": message}]
    response = openai.chat.completions.create(model=MODEL, messages=messages)
    return response.choices[0].message.content
```

`additional_context` builds a block of text to bolt onto the system prompt; `chat` sends the whole thing — system prompt plus retrieved context plus the actual conversation — to `gpt-4.1-nano`, exactly like any normal chatbot call, except now the model has the right facts in front of it. This gets wrapped in `gr.ChatInterface(chat, type="messages").launch()` for a quick UI.

### Why this is naive (and it's meant to be)

This only works if the user's exact words match a dictionary key exactly. Ask "Who is the CEO?" instead of "Who is Lancaster?" and it retrieves nothing, even though the CEO's file exists — the word "CEO" isn't a filename. There's no understanding of *meaning* here at all, only exact string matching. It also doesn't scale: with thousands of documents you can't just dump every full document that matches into the prompt — you'd blow past the context window and the cost per question would be enormous. Day 1's whole purpose is to make you feel that pain, so Day 2's solution actually lands. This also happens to be where the idea of encoder LLMs and vector embeddings gets introduced conceptually, before any code — the "why would turning words into numbers even help here?" question that Day 2 answers.

---

## ✅ Day 2 — Chunking, embeddings, and a real vector store

**Files:** `day2.ipynb`

This is where RAG stops being a toy. Three things happen, in order: **chunk** the documents into smaller pieces, turn each piece into a numerical **embedding**, and store those in a **vector database** you can search by meaning instead of exact words.

### Why chunk at all?

A whole employee file might be 800 words. If a question only needs one sentence out of it, retrieving (and paying to send to the LLM) the entire document every time is wasteful, and it also dilutes the *actually* relevant sentence among a lot of irrelevant ones. So documents get cut into smaller pieces — chunks — and each chunk is retrieved independently, based on how relevant *that specific piece* is.

```python
text_splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
chunks = text_splitter.split_documents(documents)
```

Think of this like cutting a long book into index cards, roughly 1000 characters each (`chunk_size`). The `chunk_overlap=200` means each card repeats the last 200 characters of the card before it — so if an idea happens to straddle the cut point, it isn't orphaned entirely on one card with no context. `RecursiveCharacterTextSplitter` tries to cut at sensible boundaries (paragraph breaks, then sentences, then words) rather than slicing mid-word wherever the 1000th character happens to fall.

Before splitting, documents get loaded with metadata about which folder they came from:

```python
folders = glob.glob("knowledge-base/*")
documents = []
for folder in folders:
    doc_type = os.path.basename(folder)
    loader = DirectoryLoader(folder, glob="**/*.md", loader_cls=TextLoader, loader_kwargs={'encoding': 'utf-8'})
    folder_docs = loader.load()
    for doc in folder_docs:
        doc.metadata["doc_type"] = doc_type
        documents.append(doc)
```

`doc_type` here is just the folder name (`employees`, `products`, `contracts`, `company`) — tagging every chunk with where it came from, useful later for filtering and for the visualization at the end of this notebook.

### Turning chunks into embeddings — and comparing encoder models

An embedding is a list of numbers (a vector) that represents the *meaning* of a piece of text. Picture a map where every possible sentence gets plotted as a point, and sentences with similar meaning land close together on that map — even if they don't share a single word in common. "The CEO founded the company" and "Avery started the business as its top executive" would land near each other on this map, despite having almost no vocabulary overlap, because an embedding model captures meaning, not just words. This idea traces back to older techniques like word2vec (which gave individual *words* meaningful coordinates) — modern encoder models like BERT do the same thing for whole sentences and paragraphs at once, which is what makes them useful for chunk-level retrieval.

```python
embeddings = HuggingFaceEmbeddings(model_name="all-MiniLM-L6-v2")
#embeddings = OpenAIEmbeddings(model="text-embedding-3-large")
```

Two options are shown side by side here: `all-MiniLM-L6-v2` from Hugging Face runs locally on your own machine, for free, and produces reasonably good embeddings for a project like this. `OpenAIEmbeddings` calls out to OpenAI's API, costs a small amount per call, and generally produces stronger embeddings. The notebook uses the free local one, and compares it against the OpenAI alternative to see how the resulting clusters differ.

### Chroma and FAISS — vector databases

```python
vectorstore = Chroma.from_documents(documents=chunks, embedding=embeddings, persist_directory=db_name)
```

Chroma is the database that stores every chunk's embedding (the coordinates on that meaning-map) alongside the chunk's actual text and metadata, saved to disk at `persist_directory` so you don't have to recompute everything every time you restart. Once it's built, you can ask Chroma "give me the 10 chunks whose coordinates are closest to this point" — and that's the entire retrieval mechanism. No keyword matching required anymore. (FAISS, from Meta, is the other vector database that gets mentioned alongside Chroma — same basic job, different library; the course sticks with Chroma for the notebooks.)

### Seeing it: t-SNE visualization, in 2D and 3D

Embeddings from `all-MiniLM-L6-v2` have hundreds of dimensions — impossible to look at directly. t-SNE (t-distributed stochastic neighbor embedding) is a technique that squashes high-dimensional points down to 2 or 3 dimensions while trying to preserve which points were close together originally, so humans can actually look at the result.

```python
tsne = TSNE(n_components=2, random_state=42)
reduced_vectors = tsne.fit_transform(vectors)

fig = go.Figure(data=[go.Scatter(
    x=reduced_vectors[:, 0], y=reduced_vectors[:, 1], mode='markers',
    marker=dict(size=5, color=colors, opacity=0.8),
    text=[f"Type: {t}<br>Text: {d[:100]}..." for t, d in zip(doc_types, documents)],
    hoverinfo='text'
)])
fig.show()
```

Each point is one chunk, colored by its `doc_type` (blue for products, green for employees, etc). What you're expecting to see — and generally do see — is that chunks of the same type cluster together, and that a chunk about "Avery Lancaster's job title" sits closer to other employee-bio chunks than to a contract clause. That clustering is visual proof the embeddings are actually capturing meaning, not just noise. The notebook does this in both 2D and 3D (`n_components=3`, plotted with `go.Scatter3d`) — 3D gives t-SNE a bit more room to arrange the clusters accurately, and makes it easier to eyeball how the free HuggingFace embeddings compare to OpenAI's.

---

## ✅ Day 3 — A complete RAG pipeline, then turning it into a real app

**Files:** `day3.ipynb`, `app.py`, `implementation/ingest.py`, `implementation/answer.py`

Day 2 built the database. Day 3 has two parts: first, build the actual question-answering pipeline in a notebook using LangChain; then take that prototype and turn it into a proper Gradio app backed by real Python modules instead of notebook cells, with conversation history handled properly.

### The notebook version: retriever + LLM

```python
retriever = vectorstore.as_retriever()
llm = ChatOpenAI(temperature=0, model_name=MODEL)
```

`retriever` wraps the Chroma vector store behind a standard interface — call `.invoke(question)` on it and it returns the most similar chunks, no need to manually compute embeddings and run the similarity search yourself. `llm` wraps the chat model the same way. Both LangChain objects share a common method, `.invoke()`, which is worth noticing — it's the same verb whether you're asking the retriever for documents or asking the LLM for a completion.

A quick note on temperature: `temperature=0` means the model always picks the single most probable next word/token — the most consistent, least "creative" setting, which is what you want for a factual assistant answering questions from a knowledge base. Higher temperature (up to `1`) means the model will sometimes pick a slightly-less-likely-but-still-reasonable word instead, which introduces variety at the cost of consistency. Worth knowing: `temperature=0` alone doesn't guarantee the exact same answer every single time (true reproducibility also needs a fixed random seed), it just makes answers much more consistent.

```python
SYSTEM_PROMPT_TEMPLATE = """
You are a knowledgeable, friendly assistant representing the company Insurellm.
You are chatting with a user about Insurellm.
If relevant, use the given context to answer any question.
If you don't know the answer, say so.
Context:
{context}
"""

def answer_question(question: str, history):
    docs = retriever.invoke(question)
    context = "\n\n".join(doc.page_content for doc in docs)
    system_prompt = SYSTEM_PROMPT_TEMPLATE.format(context=context)
    response = llm.invoke([SystemMessage(content=system_prompt), HumanMessage(content=question)])
    return response.content
```

This is the whole RAG loop in five lines: retrieve the relevant chunks, glue their text together into one `context` string, drop that into the `{context}` placeholder of the system prompt, and send it off. `gr.ChatInterface(answer_question).launch()` wraps it in a UI, same pattern as Day 1 — except this time, retrieval is by meaning, not by exact keyword match. Ask "Who is the CEO?" and it works now, because the embedding of "CEO" lands close to the embedding of Avery Lancaster's job title, even without sharing a word.

### Going from notebook to production: splitting into real Python modules

A notebook is great for exploring, bad for building something you'd actually ship or reuse. The next step is splitting the same logic into proper `.py` files:

- `implementation/ingest.py` — everything from Day 2's chunking-and-embedding cells, as functions (`fetch_documents`, `create_chunks`, `create_embeddings`) behind an `if __name__ == "__main__":` guard, so it runs as a standalone ingestion script instead of notebook cells you re-run by hand.
- `implementation/answer.py` — the retriever/LLM/`answer_question` logic from above, as an importable module.

The point of this split: `app.py` can now just `from implementation.answer import answer_question` and not care at all about how retrieval works internally. That's what "production" means here — not more features, just code organized so each piece has one job and can be imported/reused/tested independently.

### Conversation history — and why it actually matters for retrieval

```python
def combined_question(question: str, history: list[dict] = []) -> str:
    prior = "\n".join(m["content"] for m in history if m["role"] == "user")
    return prior + "\n" + question

def answer_question(question: str, history: list[dict] = []) -> tuple[str, list[Document]]:
    combined = combined_question(question, history)
    docs = fetch_context(combined)
    ...
```

Here's the subtlety this topic is about: if you'd asked "who is the CEO?" and then follow up with "where did they go to college?", searching the vector store using *just* "where did they go to college?" retrieves nothing useful — the word "they" carries all the meaning, and it isn't in the knowledge base. `combined_question` works around this cheaply by gluing every previous user message onto the current one before embedding and searching, so the retriever has "who is the CEO... where did they go to college?" to work with instead of just the fragment. It's a blunt tool (it doesn't summarize or rewrite anything, just concatenates), but it's the reason multi-turn conversations work at all with this pipeline. This is also where chunking bugs tend to surface in practice — if `chunk_size` is too small or overlap too thin, a fact and the context around it end up in different chunks and this kind of follow-up question is exactly what exposes it.

### `app.py` — the actual Gradio UI

```python
def format_context(context):
    result = "<h2 style='color: #ff7800;'>Relevant Context</h2>\n\n"
    for doc in context:
        result += f"<span style='color: #ff7800;'>Source: {doc.metadata['source']}</span>\n\n"
        result += doc.page_content + "\n\n"
    return result

def chat(history):
    last_message = history[-1]["content"]
    prior = history[:-1]
    answer, context = answer_question(last_message, prior)
    history.append({"role": "assistant", "content": answer})
    return history, format_context(context)
```

`answer_question` now returns *both* the answer text and the retrieved chunks (not just the answer), and `format_context` turns those chunks into a readable HTML block, listing which source file each chunk came from — so you can see exactly what the model was shown. The UI itself is a `gr.Blocks` layout — a chatbot on the left, and a Markdown panel on the right that gets updated with `format_context`'s output after every answer:

```python
with gr.Blocks(title="Insurellm Expert Assistant", theme=theme) as ui:
    ...
    with gr.Row():
        with gr.Column(scale=1):
            chatbot = gr.Chatbot(...)
            message = gr.Textbox(...)
        with gr.Column(scale=1):
            context_markdown = gr.Markdown(...)

    message.submit(
        put_message_in_chatbot, inputs=[message, chatbot], outputs=[message, chatbot]
    ).then(chat, inputs=chatbot, outputs=[chatbot, context_markdown])
```

The `.then(...)` chaining is the interesting bit: submitting the textbox first runs `put_message_in_chatbot` (which just appends the user's message to the chat history and clears the textbox), and *then*, once that finishes, runs `chat` (which actually calls the RAG pipeline and updates both the chatbot and the context panel). Splitting it into two steps like this is what makes the user's own message appear in the chat window immediately, rather than waiting for the whole RAG round-trip before anything shows up on screen.

---

## 🟡 Day 4 — Evaluation (in progress)

**Files:** `day4.ipynb` — covered · `evaluator.py` — not yet covered

The notebook opens by saying this directly: evaluation is arguably more important than the RAG architecture itself. It's easy to build *something* that answers questions; it's much harder to know whether it's actually any good, and where it's weak. Without measuring it, you're just guessing.

### ✅ The test set

```python
tests = test.load_tests()
example = tests[0]
print(example.question)          # "Who won the prestigious IIOTY award in 2023?"
print(example.category)          # "direct_fact"
print(example.reference_answer)  # "Maxine Thompson won the prestigious Insurellm Innovator of the Year (IIOTY) award in 2023."
print(example.keywords)          # ['Maxine', 'Thompson', 'IIOTY']
```

150 test questions, each with a known-correct `reference_answer`, a handful of `keywords` that a good retrieval should surface, and a `category` — `direct_fact`, `temporal`, `spanning`, `comparative`, `numerical`, `relationship`, `holistic` — different *kinds* of question that stress different parts of the system (a `spanning` question needs facts pulled from multiple documents; a `temporal` one needs the model to reason about dates). This test data is defined as a Pydantic model (`TestQuestion`), which is what gives you the validation and clean attribute access (`example.question` instead of `example["question"]`) for free.

### ✅ Retrieval metrics: is the right chunk even being found?

```python
evaluate_retrieval(example)
# RetrievalEval(mrr=0.1666..., ndcg=0.2871..., keywords_found=2, total_keywords=3, keyword_coverage=66.66...)
```

This checks whether the retrieved chunks actually contain the expected keywords, and *how highly ranked* they are — a keyword buried in the 9th retrieved chunk out of 10 is technically "found," but much less useful than one in the 1st chunk, because prompts have limited room and LLMs pay more attention to earlier context. Two metrics capture this:

- **MRR (Mean Reciprocal Rank):** for each keyword, find the rank of the first chunk containing it, take `1 / rank`. Found in chunk #1 → score `1.0`. Found in chunk #4 → score `0.25`. Never found → `0.0`. Then average across all the keywords for that question.
- **nDCG (Normalized Discounted Cumulative Gain):** similar spirit, but instead of only caring about the first hit, it gives (discounted) credit for *every* chunk that contains the keyword, and normalizes against the best possible ordering, so the score always lands between 0 and 1.

**Keyword coverage** is the simplest of the three — just the percentage of expected keywords that showed up anywhere in the retrieved chunks at all, regardless of rank.

### ✅ Answer metrics: is the final answer actually good? (LLM-as-judge)

```python
eval, answer, chunks = evaluate_answer(example)
print(eval.feedback)      # "The answer correctly identifies Maxine as the winner..."
print(eval.accuracy)      # 5.0
print(eval.completeness)  # 4.0
print(eval.relevance)     # 5.0
```

This is a different kind of check entirely — instead of measuring whether the right *chunks* were retrieved, it measures whether the final *generated answer* is actually good, by handing the question, the generated answer, and the reference answer to another LLM and asking it to grade accuracy, completeness, and relevance on a 1-5 scale each, with written feedback explaining the score, using a structured output (another Pydantic model, `AnswerEval`) so the grades come back as clean numbers instead of text you'd have to parse. This pattern — using an LLM to grade another LLM's output against a reference — is usually called "LLM-as-judge." It scales far better than a human reading and scoring hundreds of answers by hand, though it's obviously only as trustworthy as the judge model itself.

### 🔜 Not yet covered: the evaluation dashboard, and tuning experiments

Three things from the syllabus for Day 4 haven't been watched yet, so — deliberately — no full code walkthrough for these below, just what they're for, so it's easy to find this section again once they're done:

- **A Gradio dashboard for the evaluation** (`evaluator.py`) — instead of running `evaluate_retrieval`/`evaluate_answer` one test at a time in notebook cells, this wraps a full sweep over all 150 tests in a UI, with a progress bar, color-coded MRR/nDCG/keyword-coverage/accuracy scores (green/amber/red against a threshold), and a bar chart breaking scores down by question `category` — so instead of one average number, you can see at a glance that, say, `temporal` questions are scoring worse than `direct_fact` ones. It's already sitting in this repo (it was one of the files uploaded), just not walked through yet here.
- **Experimenting with chunking strategies and embedding models** — going back to Day 2's `chunk_size`/`chunk_overlap` and embedding model choice, and re-running the Day 4 evaluation after each change to see the score move.
- **Testing OpenAI's embedding model specifically** — swapping the free HuggingFace embeddings for `OpenAIEmbeddings` and checking whether the paid option earns its cost in better evaluation scores.

---

## 🔜 Day 5 — Not yet started: advanced RAG techniques

**Files:** `day5.ipynb` (the "Let's go PRO" notebook), `pro_implementation/`

Everything below is a preview, not a lesson already learned — pulled from the actual course code (via the official repo, since the Day 5 slides didn't come through when they were uploaded here) so it's ready and accurate whenever this day actually gets started. The gist, from the syllabus: pre-processing/chunking gets smarter, retrieval gets a second, more careful pass, questions get rewritten before searching, and — per the video titles — query expansion and GraphRAG get at least a conceptual mention, plus a final challenge.

This section deliberately throws out LangChain and Chroma's `from_documents` convenience wrapper in favor of talking to the OpenAI and Chroma APIs directly — the point being to show what's actually happening underneath the framework, and to push the MRR score noticeably higher than Day 4's baseline (the syllabus title literally references going "From 0.73 to 0.91 MRR").

**1. LLM-driven ("semantic") chunking, instead of a fixed character count.** Rather than slicing every document at exactly 1000 characters, an LLM reads the whole document and decides where the natural chunk boundaries are, producing a `headline`, `summary`, and the `original_text` for each:

```python
class Chunk(BaseModel):
    headline: str = Field(description="A brief heading for this chunk...")
    summary: str = Field(description="A few sentences summarizing the content...")
    original_text: str = Field(description="The original text of this chunk...")

    def as_result(self, document):
        metadata = {"source": document["source"], "type": document["type"]}
        return Result(page_content=self.headline + "\n\n" + self.summary + "\n\n" + self.original_text, metadata=metadata)
```

The embedded text for each chunk becomes `headline + summary + original_text` glued together — so the embedding captures "what this chunk is about," not just its raw wording. This tends to retrieve more accurately, at the cost of an LLM call (and therefore money and time) per document during ingestion, instead of a free, instant character-count split. Chunking a whole knowledge base one document at a time this way would be slow, so the ingestion script runs several of these LLM calls in parallel with `multiprocessing.Pool`.

**2. Reranking.** Vector similarity search is fast but approximate. Reranking retrieves a wide net of candidates first, then has an LLM actually read all of them and re-order by true relevance:

```python
def rerank(question, chunks):
    system_prompt = "You are a document re-ranker. ... rank order the provided chunks by relevance..."
    ...
    response = completion(model=MODEL, messages=messages, response_format=RankOrder)
    order = RankOrder.model_validate_json(reply).order
    return [chunks[i - 1] for i in order]
```

Think of it as a two-stage hiring process: vector search is the resume-screening bot that quickly pulls 20 plausible candidates from a pile of thousands; the reranking LLM is the actual interviewer who reads all 20 properly and decides who's really the best fit, in what order.

**3. Query rewriting (and query expansion).** Conversations are messy — "what about the one before that?" means nothing to a vector search on its own. Before searching, an LLM turns the raw question (plus conversation history) into one clean, standalone query — a more careful version of Day 3's `combined_question` trick:

```python
def rewrite_query(question, history=[]):
    """Rewrite the user's question to be a more specific question that is more
    likely to surface relevant content in the Knowledge Base."""
    ...
    response = completion(model=MODEL, messages=[{"role": "system", "content": message}])
    return response.choices[0].message.content
```

"Query expansion" (mentioned alongside reranking in the syllabus) is the related idea of generating *several* alternate phrasings of a question and searching with all of them, then merging the results — casting a wider net than a single rewritten query alone. "GraphRAG" also gets a mention in the syllabus — a different family of technique entirely, where documents are turned into a knowledge graph (entities and their relationships) instead of independent chunks, so questions that need multi-hop reasoning across connected facts can be answered by traversing the graph rather than hoping one chunk happens to contain everything. There's no committed notebook code for GraphRAG in this repo, so treat it as a term to recognize rather than something implemented here.

All three combine in the final `answer_question`:

```python
def answer_question(question: str, history: list[dict] = []) -> tuple[str, list]:
    query = rewrite_query(question, history)
    chunks = fetch_context(query)   # embed -> search -> rerank
    messages = make_rag_messages(question, history, chunks)
    response = completion(model=MODEL, messages=messages)
    return response.choices[0].message.content, chunks
```

Rewrite the query, retrieve broadly, rerank down to the best, then answer — a noticeably more capable (and noticeably slower and more expensive) pipeline than Day 3's five-line version, for the same reason a careful research assistant is slower than a quick Google search.

### The final challenge

The syllabus's last Day 5 topic is framed as a direct challenge: beat the instructor's evaluation results, and build a knowledge worker on your own data. That's not really a new concept to learn on top of everything above — it's applying the whole week (chunking, embeddings, retrieval, evaluation, and these advanced techniques) to your own choice of documents instead of the course's Insurellm sample data. That's exactly what **RAGtriever** (the project sitting alongside these notes) already is: the same pipeline, generalized so it works on whatever `.md` files get pointed at it, with both the Day 3 pipeline and the Day 5 advanced pipeline built in side by side. It'll be waiting, built and ready, for whenever Day 5 actually gets started.

---

## Cheat sheet — Week 5 at a glance

| Day | Status | Adds | Key idea |
|---|---|---|---|
| 1 | ✅ Done | Naive keyword lookup | Exact string matching; proves the concept, breaks immediately at scale |
| 2 | ✅ Done | Chunking, embeddings, Chroma, t-SNE (2D + 3D) | Search by *meaning* instead of exact words |
| 3 | ✅ Done | LangChain retriever + LLM, production modules, Gradio UI, conversation history | The actual RAG loop, shipped as a real app |
| 4 | 🟡 In progress | Evaluation (MRR, nDCG, LLM-as-judge) done; dashboard + tuning experiments still ahead | You can't improve what you don't measure |
| 5 | 🔜 Not started | Semantic chunking, reranking, query rewriting/expansion, GraphRAG (mention), the final challenge | Make retrieval measurably better, then prove it |

## Glossary

- **RAG (Retrieval-Augmented Generation):** answering a question by first retrieving relevant text, then handing it to an LLM alongside the question — an open-book exam instead of a closed-book one.
- **Chunk:** a smaller piece of a larger document, split so that retrieval can be precise and cheap instead of dumping whole documents into every prompt.
- **Embedding:** a list of numbers representing a piece of text's meaning; texts with similar meaning produce numerically close vectors.
- **Vector store (e.g. Chroma, FAISS):** a database built to search by "which stored vectors are closest to this one," instead of by exact match.
- **Retriever:** the component that takes a question, embeds it, and returns the most similar chunks from the vector store.
- **Reranking:** a second, more careful pass — usually an LLM — that re-orders a batch of retrieved chunks by actual relevance, after an initial fast-but-approximate vector search.
- **Query rewriting / expansion:** using an LLM to turn a messy, conversational question into one (or several) clean, self-contained search queries before retrieval.
- **GraphRAG:** a RAG variant that retrieves from a knowledge graph of entities and relationships instead of independent text chunks, aimed at multi-hop questions.
- **MRR / nDCG:** metrics that score retrieval quality by how highly-ranked the correct results are, not just whether they show up at all.
- **LLM-as-judge:** using an LLM to grade another LLM's output (here, an answer) against a reference, usually because grading by hand doesn't scale.
- **Temperature:** how much a model deviates from always picking its single most-likely next token; `0` is most consistent, higher values add variety.

## What's next to look at

Finish Day 4 (the `evaluator.py` dashboard walkthrough is already drafted above, just marked as upcoming), then Day 5. The **RAGtriever** project sits alongside these notes as its own standalone repo — `README.md` for what it is, `SETUP.md` to actually run it, `NOTES.md` for a file-by-file code walkthrough of how the generalization was done — and already has both the Day 3 pipeline and the Day 5 advanced pipeline built in, ready for whenever that part of the course gets started.
