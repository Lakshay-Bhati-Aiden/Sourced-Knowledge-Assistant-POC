# 🏗️ Sourced: Knowledge Assistant (POC): Architecture and Execution Guide

> **Code version:** the project folder on **26 Nov 2026**, including that day's fixes (`loader.py` line 11, `config.py` lines 22–23).
> **Companion files:** `APPLICATION_GUIDE.md` (full explanations), `COMMANDS.md` (command reference) and `GETTING_STARTED.md` (setup steps for other people).
> Diagrams are written in **Mermaid**, which GitHub draws automatically when you view this file there. In VS Code, the Markdown preview may need a Mermaid extension.

---

## How to read the diagrams

| Label | Meaning |
|---|---|
| ✅ **Code-derived** | Every box and arrow matches a cited line in your source files |
| 🔎 **Provisional** | Includes behaviour **inferred** from library knowledge (Streamlit, ChromaDB, OpenAI) that the project files alone can't prove |
| 📈 **Runtime evidence** | Something observed from a real run: your `logs/app.log`, `eval/results.csv`, database file or screenshots |

> **Important:** reading code shows what *should* happen. Only running it, with breakpoints, logs or tests, shows what *does* happen. Section 9 explains how to check each diagram yourself.

---

## 1. High-level architecture ✅ Code-derived

```mermaid
flowchart LR
    U["User in a web browser"] -->|"upload, click, type"| APP["app.py<br/>Streamlit UI"]

    subgraph PC["Your computer"]
        APP --> RAG["src/rag.py<br/>retrieve, filter, prompt, answer"]
        APP --> VS["src/vectorstore.py<br/>ingest, search, count, clear"]
        RAG --> VS
        VS --> LD["src/loader.py<br/>PDF/TXT to pages"]
        VS --> CH["src/chunker.py<br/>pages to chunks"]
        VS --> EM["src/embeddings.py<br/>OpenAI client"]
        RAG --> EM
        CFG["src/config.py<br/>settings + .env key"]
        LOGM["src/logger.py"]
        APP --> LOGM
        RAG --> LOGM
        VS --> LOGM
        LOGM --> LOGF[("logs/app.log")]
        VS --> DB[("chroma_db/<br/>ChromaDB on disk")]
        ENV[(".env<br/>API key")] -.->|"read once at start"| CFG
        EV["eval/run_eval.py"] --> RAG
        EV --> VS
        EV --> RES[("eval/results.csv")]
    end

    subgraph NET["Internet"]
        OAI["OpenAI API<br/>embeddings + chat"]
    end

    EM <-->|"HTTPS: text out, vectors and answers back"| OAI
```

**What each layer does**

| Layer | Files | Responsibility | Evidence |
|---|---|---|---|
| Interface | `app.py` | Upload, buttons, chat, sources display | `app.py` 40–109 |
| RAG logic | `src/rag.py` | Threshold, prompt, model call, sources | `rag.py` 30–63 |
| Data access | `src/vectorstore.py` | The **only** module that talks to ChromaDB | `vectorstore.py` 12–91 |
| Pipeline steps | `src/loader.py`, `src/chunker.py`, `src/embeddings.py` | Read, split, embed | See Section 6 |
| Cross-cutting | `src/config.py`, `src/logger.py` | Settings, key, logging | `config.py`, `logger.py` |
| Quality | `eval/run_eval.py` | Scores the real pipeline on 20 questions | `run_eval.py` 19–102 |

**Design choice:** the UI only *calls* `src/` functions. You could swap Streamlit for another interface without touching the RAG logic.

---

## 2. Module import map ✅ Code-derived

An arrow means "imports from". There are **no circular imports**.

```mermaid
flowchart TD
    app["app.py"] --> config["src/config.py"]
    app --> vectorstore["src/vectorstore.py"]
    app --> rag["src/rag.py"]
    app --> logger["src/logger.py"]
    rag --> config
    rag --> embeddings["src/embeddings.py"]
    rag --> vectorstore
    rag --> logger
    vectorstore --> config
    vectorstore --> loader["src/loader.py"]
    vectorstore --> chunker["src/chunker.py"]
    vectorstore --> embeddings
    vectorstore --> logger
    chunker --> config
    chunker --> loader
    embeddings --> config
    run_eval["eval/run_eval.py"] --> config
    run_eval --> rag
    run_eval --> vectorstore
```

| File | Import lines | Imports |
|---|---|---|
| `app.py` | 7–10 | `OPENAI_API_KEY`; `ingest_file`, `count_chunks`, `clear_collection`; `answer_question`; `logger` |
| `src/rag.py` | 4–7 | `CHAT_MODEL`, `TOP_K`, `MIN_SCORE`; `get_client`; `search`; `logger` |
| `src/vectorstore.py` | 5–9 | `CHROMA_DIR`, `COLLECTION_NAME`, `TOP_K`; `load_document`; `chunk_pages`; `embed_texts`, `embed_query`; `logger` |
| `src/chunker.py` | 4–5 | `CHUNK_SIZE`, `CHUNK_OVERLAP`; `load_document` (only used by its test block) |
| `src/embeddings.py` | 4 | `OPENAI_API_KEY`, `EMBEDDING_MODEL` |
| `eval/run_eval.py` | 5–7 | `TOP_K`, `MIN_SCORE`, `CHUNK_SIZE`, `CHUNK_OVERLAP`; `answer_question`, `NOT_FOUND`; `search`, `count_chunks` |
| `src/config.py`, `src/logger.py`, `src/loader.py` | — | Only Python's standard library and outside packages |

**Import-time side effects** ✅:

- Importing `config.py` runs `load_dotenv(override=True)` (line 6).
- Importing `logger.py` creates `logs/` (line 7) and opens `logs/app.log` (lines 17–22).

---

## 3. Document ingestion sequence ✅ Code-derived · 📈 Runtime evidence

```mermaid
sequenceDiagram
    actor User
    participant App as app.py
    participant VS as vectorstore.py
    participant LD as loader.py
    participant CH as chunker.py
    participant EM as embeddings.py
    participant OAI as OpenAI API
    participant DB as ChromaDB (chroma_db)
    participant LOG as logs/app.log

    User->>App: Upload PDF and click Process documents (lines 44-48)
    App->>App: Save bytes to a temporary folder, original name (lines 50-53)
    App->>VS: ingest_file(path) (line 55)
    VS->>LD: load_document(path) (line 43)
    alt text extracted
        LD->>LD: load_pdf reads page by page, pages numbered from 1
        LD-->>VS: page records (text, source, page)
        VS->>CH: chunk_pages(pages) (line 44)
        CH-->>VS: chunk records with fixed IDs
        VS->>DB: get_collection() (line 29)
        VS->>EM: embed_texts(chunk texts) (line 30)
        EM->>OAI: embeddings.create(model, input) (embeddings.py line 28)
        OAI-->>EM: one 1536-number vector per chunk
        EM-->>VS: vectors
        VS->>DB: upsert(ids, embeddings, documents, metadatas) (lines 31-36)
        VS->>LOG: Document processed successfully, N chunks (line 46)
        VS-->>App: N
        App-->>User: Green message "N chunk(s) added" (line 56)
    else empty, scanned or unsupported file
        LD-->>VS: raises ValueError (loader.py lines 39-48)
        VS->>LOG: Document processing failed (ValueError) (lines 49-52)
        VS-->>App: error re-raised (line 53)
        App-->>User: Red message with the loader's text (lines 57-58)
    end
    App->>App: Temporary folder deleted when the with-block ends (line 50)
    App->>DB: count_chunks() for the sidebar metric (line 63)
    App-->>User: Updated "Chunks in knowledge base"
```

**Other failure:** if the OpenAI call fails (for example a rejected key or no network), the error travels up through `ingest_file`, which logs its type and re-raises (48–53). `explain_error()` then shows a specific message (`app.py` 59–60, 15–24).

📈 **Runtime evidence:**

- `logs/app.log` contains `Document processed successfully: 5 chunk(s)` (26 Nov, 01:36 and 01:38).
- `upload.png` shows `acme_onboarding_guide.pdf: 5 chunk(s) added`.
- `chroma.sqlite3` holds 5 records with `id`, `source` and `page` exactly as the `upsert` builds them. (They still have the old page numbers until the rebuild.)

---

## 4. Question-answering sequence ✅ Code-derived · 📈 Runtime evidence

```mermaid
sequenceDiagram
    actor User
    participant App as app.py
    participant SS as st.session_state
    participant RAG as rag.py
    participant VS as vectorstore.py
    participant EM as embeddings.py
    participant OAI as OpenAI API
    participant DB as ChromaDB
    participant LOG as logs/app.log

    User->>App: Type a question and press Enter (line 91)
    App->>SS: Append user message (line 92)
    App->>VS: count_chunks() (line 97)
    alt knowledge base is empty
        App-->>User: Please upload and process a document first (line 98)
    else chunks are stored
        App->>RAG: answer_question(question) (line 102)
        RAG->>VS: search(question, 5) (rag.py line 37)
        VS->>EM: embed_query(question) (vectorstore.py line 62)
        EM->>OAI: embeddings.create
        OAI-->>EM: question vector
        VS->>DB: query(query_embeddings, n_results) (lines 61-65)
        DB-->>VS: closest chunks with distances
        VS-->>RAG: hits, score = 1 - distance (line 74)
        RAG->>LOG: Question processed, N retrieved (line 38)
        alt no hit scores at least MIN_SCORE 0.3 (layer 1)
            RAG->>LOG: No chunks passed the relevance threshold (line 43)
            RAG-->>App: NOT_FOUND, no sources, used_llm False (line 44)
        else at least one relevant hit
            RAG->>RAG: build_context(relevant) numbered [1], [2] (lines 22-27, 47)
            RAG->>OAI: chat.completions.create with rules + context + question (lines 50-57)
            OAI-->>RAG: answer text (line 58)
            RAG->>RAG: sources emptied if answer is the refusal (line 61)
            RAG->>LOG: Answer generated Successfully (line 62)
            RAG-->>App: answer, sources, used_llm True (line 63)
        end
        App-->>User: Answer and Sources box (lines 106-107)
    end
    App->>SS: Append assistant message with sources (line 109)
```

📈 **Runtime evidence for both branches:**

| Evidence | Shows |
|---|---|
| `logs/app.log` 01:39:03 "Question processed…" → 01:39:06 "Answer generated Successfully" | The **model was called** |
| `logs/app.log` 01:39:38 "Question processed…" → "No chunks passed the relevance threshold" | Layer 1 **refused without calling the model** |
| `results.csv`: business-class question, score 0.276, `used_llm = False` | Layer 1 branch |
| `results.csv`: "Who is the CEO of Acme?", score 0.48, `used_llm = True`, refused | Layer 2 (prompt) branch |

---

## 5. Create, read, update and delete sequences

| Operation | Status | Diagram |
|---|---|---|
| Create (ingest a document) | ✅ Implemented | Section 3 |
| Duplicate upload | ✅ Implemented (upsert) | 5.1 |
| Read: search | ✅ Implemented | Section 4 (the `search` part) |
| Read: count | ✅ Implemented | 5.2 |
| Read: list documents or fetch records | **Not implemented** | — |
| Update or replace a document | **Not implemented** | — (re-uploading isn't a true update; see 5.1) |
| Delete one document | **Not implemented** | — |
| Delete everything | ✅ Implemented | 5.3 |

### 5.1 Duplicate upload (upsert) ✅ Code-derived · 🔎 Provisional for the changed-content case

```mermaid
sequenceDiagram
    actor User
    participant App as app.py
    participant VS as vectorstore.py
    participant CH as chunker.py
    participant DB as ChromaDB

    User->>App: Process the same file again
    App->>VS: ingest_file(path) (line 55)
    VS->>CH: chunk_pages(pages)
    CH-->>VS: same IDs, e.g. acme_onboarding_guide.pdf-p1-c0 (chunker.py line 23)
    VS->>DB: upsert(ids, ...) (lines 31-36)
    alt same content, same IDs
        DB-->>VS: existing records replaced, count unchanged
    else fewer chunks than before (changed content or chunk size)
        DB-->>VS: matching IDs replaced, leftover old IDs remain
    end
    VS-->>App: N chunks processed (line 37)
    App-->>User: "N chunk(s) added" even if nothing new was stored (line 56)
```

📈 During the build, the count "stayed the same after ingesting twice". Your `answer.png` shows 9 chunks, which fits leftovers from the earlier `CHUNK_SIZE` of 500.

### 5.2 Count (runs on every rerun) ✅ Code-derived

```mermaid
sequenceDiagram
    participant App as app.py
    participant VS as vectorstore.py
    participant DB as ChromaDB

    App->>VS: count_chunks() (app.py line 63, also line 97)
    VS->>DB: get_collection().count() (vectorstore.py lines 79-80)
    DB-->>VS: number of stored records
    VS-->>App: number
    Note over App: Shown as "Chunks in knowledge base", no API call
```

### 5.3 Delete everything (Clear knowledge base) ✅ Code-derived

```mermaid
sequenceDiagram
    actor User
    participant App as app.py
    participant SS as st.session_state
    participant VS as vectorstore.py
    participant DB as ChromaDB

    User->>App: Click Clear knowledge base (line 65)
    App->>VS: clear_collection() (line 66)
    VS->>DB: delete_collection("knowledge_base") (line 89)
    Note over VS,DB: Any error is silently ignored (lines 90-91)
    App->>SS: messages = [] (line 67)
    App->>App: st.rerun() (line 68)
    App->>VS: count_chunks() on the new run
    VS->>DB: get_or_create_collection() creates an empty one (lines 18-22)
    App-->>User: Count 0, empty chat
```

---

## 6. Function call map ✅ Code-derived

The map is split in two so it stays readable. Each box shows the function and its line range.

### 6.1 Documents: process, count, clear

```mermaid
flowchart TD
    P["app.py: Process documents<br/>lines 48-60"] --> ING["vectorstore.ingest_file()<br/>40-53"]
    P -->|"on error"| EXP["app.py: explain_error()<br/>15-26"]
    ING --> LDOC["loader.load_document()<br/>31-49"]
    LDOC --> LPDF["loader.load_pdf() 7-19<br/>or load_txt() 21-30"]
    ING --> CHK["chunker.chunk_pages()<br/>8-28"]
    ING --> ADD["vectorstore.add_chunks()<br/>25-37"]
    ADD --> GC["vectorstore.get_collection()<br/>12-22"]
    ADD --> ET["embeddings.embed_texts()<br/>19-30"]
    ET --> GCL["embeddings.get_client()<br/>9-16"]
    ET --> OAI["OpenAI embeddings API"]
    GC --> DB[("chroma_db")]
    M["app.py: sidebar metric<br/>line 63"] --> CNT["vectorstore.count_chunks()<br/>79-80"]
    CNT --> GC
    C["app.py: Clear knowledge base<br/>lines 65-68"] --> CLR["vectorstore.clear_collection()<br/>83-91"]
    CLR --> DB
```

### 6.2 Questions: answer and display

```mermaid
flowchart TD
    Q["app.py: chat input<br/>lines 91-109"] --> CNT["vectorstore.count_chunks()<br/>79-80"]
    Q --> ANS["rag.answer_question()<br/>30-63"]
    Q -->|"on error"| EXP["app.py: explain_error()<br/>15-26"]
    Q --> SHOW["app.py: show_sources()<br/>29-36"]
    ANS --> SRCH["vectorstore.search()<br/>56-76"]
    SRCH --> GC["vectorstore.get_collection()<br/>12-22"]
    SRCH --> EQ["embeddings.embed_query()<br/>33-35"]
    EQ --> ET["embeddings.embed_texts()<br/>19-30"]
    ET --> OAI1["OpenAI embeddings API"]
    ANS --> CTX["rag.build_context()<br/>22-27"]
    ANS --> GCL["embeddings.get_client()<br/>9-16"]
    GCL --> OAI2["OpenAI chat API<br/>called at rag.py 50-57"]
    GC --> DB[("chroma_db")]
```

`eval/run_eval.py` calls `count_chunks()` (line 62), `search()` (line 27) and `answer_question()` (line 32). Each `src` file's test block (`if __name__ == "__main__":`) calls that file's own functions.

---

## 7. Database and external API boundaries

### 7.1 Where data lives and what crosses each boundary ✅ Code-derived

```mermaid
flowchart TB
    subgraph MEM["In memory only (lost when the app stops)"]
        SS["st.session_state.messages<br/>questions, answers, sources"]
        VARS["pages, chunks, vectors, hits, prompt<br/>(local variables)"]
        UP["Uploaded file bytes"]
    end
    subgraph DISK["On disk, ignored by Git"]
        DB[("chroma_db/<br/>IDs, vectors, chunk text, source, page")]
        LOGF[("logs/app.log<br/>event counts and error types only")]
        ENV[(".env<br/>API key")]
        TMP[("Temporary upload folder<br/>deleted after processing")]
    end
    subgraph GIT["On disk, tracked by Git"]
        CODE["Source code, requirements.txt, README"]
        PDF["data/sample_docs/acme_onboarding_guide.pdf"]
        RES["eval/questions.csv, eval/results.csv"]
    end
    subgraph OPENAI["OpenAI API (internet)"]
        E1["embeddings.create<br/>embeddings.py 28"]
        C1["chat.completions.create<br/>rag.py 50-57"]
    end

    UP --> TMP --> VARS
    VARS -->|"chunk texts and questions"| E1
    E1 -->|"vectors"| VARS
    VARS -->|"rules + relevant chunk text + question"| C1
    C1 -->|"answer text"| VARS
    VARS --> DB
    VARS --> SS
    VARS -.->|"counts and error type names only"| LOGF
```

### 7.2 Boundary table

| Boundary | What crosses it | Where in the code | Never crosses it |
|---|---|---|---|
| Your computer → **OpenAI embeddings** | Chunk text (when processing); question text (when asking) | `embeddings.py` 28, called from `vectorstore.py` 30 and 62 | Logs, files, database |
| Your computer → **OpenAI chat** | System rules, the relevant chunks' text, the question | `rag.py` 50–57 | Earlier chat turns, other chunks |
| App → **ChromaDB** (local) | IDs, vectors, chunk text, `{source, page}`; queries by vector | `vectorstore.py` 31–36, 61–65, 79–80, 89 | Anything leaving your computer (ChromaDB is local; telemetry is off at lines 16 and 86) |
| App → **log file** | Event messages with counts, and error type names | `vectorstore.py` 46/49, `rag.py` 38/43/62, `app.py` 25 | Questions, answers, document text, keys |
| Project → **GitHub** | Tracked files only | `.gitignore` | `.env`, `.venv/`, `chroma_db/`, `logs/` (✅ never in history) |
| Streamlit → **usage statistics** | Nothing | `.streamlit/config.toml` (`gatherUsageStats = false`) | — |

🔎 What OpenAI does with data it receives is governed by its API terms, which aren't visible from the code.

---

## 8. Streamlit rerun, caching and session state (as implemented)

### 8.1 The rerun cycle ✅ Code-derived · 🔎 Provisional where marked

```mermaid
flowchart TD
    EVT["Event: page opened, file chosen,<br/>button clicked or question sent"] --> RUN["Streamlit runs app.py from line 1"]
    RUN --> CFG["Page settings (line 12)"]
    CFG --> SB["Sidebar drawn (lines 40-46)"]
    SB --> PB{"Process documents<br/>clicked on this run? (line 48)"}
    PB -- yes --> ING["Ingest each file (lines 49-60)"]
    PB -- no --> MET
    ING --> MET["Metric: count_chunks() (line 63)"]
    MET --> CB{"Clear clicked<br/>on this run? (line 65)"}
    CB -- yes --> CLR["clear_collection(), messages = [] (lines 66-67)"]
    CLR --> RR["st.rerun() starts a new run at once (line 68)"]
    RR --> RUN
    CB -- no --> KEY{"OPENAI_API_KEY set? (line 76)"}
    KEY -- no --> STOP["Red message, st.stop() (lines 77-78)<br/>chat not drawn"]
    KEY -- yes --> INIT{"messages in session_state? (line 80)"}
    INIT -- no --> NEW["Create empty list (line 81)"]
    INIT -- yes --> REPLAY
    NEW --> REPLAY["Redraw every saved message (lines 84-88)"]
    REPLAY --> Q{"New chat input<br/>on this run? (line 91)"}
    Q -- yes --> ANS["Answer, then save both messages (lines 92-109)"]
    Q -- no --> WAIT["Wait for the next event"]
    ANS --> WAIT
    STOP --> WAIT
    WAIT --> EVT
```

**Key behaviours**

| Behaviour | Status | Evidence |
|---|---|---|
| The whole script reruns on every interaction | 🔎 Streamlit's documented model | Why lines 84–88 must redraw history |
| `st.button(...)` is `True` only on the run right after its click | 🔎 Streamlit behaviour | Lines 48 and 65 |
| `st.chat_input(...)` returns text only on the run after Enter; otherwise `None` | 🔎 Streamlit behaviour | Line 91 |
| `st.rerun()` immediately starts a fresh run | 🔎 Streamlit behaviour | Line 68 |
| `st.stop()` ends the current run (the sidebar has already been drawn) | ✅ Order in code · 🔎 Streamlit behaviour | Lines 40–68 run before 76–78 |
| `count_chunks()` runs on **every** rerun | ✅ | Line 63 is outside any condition |

### 8.2 Session state lifetime 🔎 Provisional

```mermaid
stateDiagram-v2
    [*] --> Empty: New browser session, messages = [] (line 81)
    Empty --> HasMessages: Question answered, two messages saved (lines 92, 109)
    HasMessages --> HasMessages: More questions, or any rerun (history kept)
    HasMessages --> Empty: Clear knowledge base (line 67)
    HasMessages --> [*]: Page refresh or app restart (assumed)
    Empty --> [*]: Page refresh or app restart (assumed)
```

| Stored in `st.session_state` | Kept between reruns | Kept after refresh or restart |
|---|---|---|
| `messages`: a list of `{"role", "content"}` and, for the assistant, `"sources"` | ✅ Yes (that's its purpose) | 🔎 No: a refresh starts a new session |

### 8.3 Caching as implemented

| Kind of caching | Used? | Details |
|---|---|---|
| `st.cache_data` / `st.cache_resource` | **No** ✅ | Neither appears in `app.py` |
| Python's own module caching | 🔎 Yes, automatically | `config.py`, `logger.py` and the `_client` in `embeddings.py` are set up once per running process. That's why `.env` changes need a restart |
| OpenAI client reuse | ✅ Yes | `get_client()` creates the client once (`embeddings.py` 11–16) |
| ChromaDB client | Created on each call ✅ | `get_collection()` (14–17) and `clear_collection()` (85–87) make a new client object each time. 🔎 ChromaDB shares the underlying connection for the same folder within one process |
| Answer or embedding caching | **No** ✅ | The same question asked twice makes the API calls twice |

💡 Possible improvement (not implemented): cache the ChromaDB collection with `st.cache_resource`, and confirm before clearing.

---

## 9. How to verify these diagrams yourself

Repository inspection proves **structure** (which function calls which). Running the code proves **behaviour**. Use the three methods below. None of them requires changing your app's logic.

### 9.1 Breakpoints in VS Code (💡 recommended setup, not in the project yet)

Create `.vscode/launch.json` with:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Streamlit app",
      "type": "debugpy",
      "request": "launch",
      "module": "streamlit",
      "args": ["run", "app.py"],
      "cwd": "${workspaceFolder}",
      "justMyCode": true
    },
    {
      "name": "Debug one RAG question (terminal)",
      "type": "debugpy",
      "request": "launch",
      "module": "src.rag",
      "args": ["How long do I have to submit expenses?"],
      "cwd": "${workspaceFolder}",
      "justMyCode": true
    }
  ]
}
```

Then:

1. Click in the margin left of a line number to set a red-dot **breakpoint**.
2. Open **Run and Debug** (Ctrl + Shift + D), choose a configuration and press **F5**.
3. When execution stops, hover over variables or use the **Variables** panel. **F10** steps over a line, **F11** steps into a function.

This file contains no secrets, so it's safe to commit.

**Where to put breakpoints, by diagram:**

| Diagram step | Breakpoint | What to look at |
|---|---|---|
| Ingestion: load | `vectorstore.py` 44 | `pages`: 4 items with `page` 1–4 (confirms the page fix) |
| Ingestion: chunk | `vectorstore.py` 45 | `chunks`: 5 items; check the `id` values |
| Ingestion: embed | `vectorstore.py` 31 | `vectors`: length 5, each with 1,536 numbers |
| Q&A: retrieve | `rag.py` 41 | `hits`: scores and pages, best first |
| Q&A: layer 1 | `rag.py` 42 | `relevant`: empty means the model won't be called |
| Q&A: generate | `rag.py` 58 | `user_prompt` (numbered passages) and `response` |
| Q&A: sources | `rag.py` 63 | `sources` is empty if the answer is the refusal |
| Session state | `app.py` 109 | `st.session_state.messages` grows by two per question |
| Rerun cycle | `app.py` 63 | Hit on **every** interaction, which confirms reruns |
| Clear | `vectorstore.py` 89 | Steps into `delete_collection`. Watch for a swallowed error at 90–91 |

🔒 While debugging, the Variables panel can show your API key (`OPENAI_API_KEY`). Don't screenshot or share that panel.

### 9.2 Logs

Open `logs/app.log` after each action. The expected sequences ✅ come from the log calls in the code:

| Action | Expected log lines, in order |
|---|---|
| Process a document | `INFO | Document processed successfully: 5 chunk(s)` |
| A document fails | `ERROR | Document processing failed (ValueError)` (or another error type) |
| Answered question | `INFO | Question processed: 5 retrieved chunks(s)` → `INFO | Answer generated Successfully` |
| Refused by layer 1 | `INFO | Question processed: 5 retrieved chunks(s)` → `INFO | No chunks passed the relevance threshold` |
| Unexpected UI error | `ERROR | Unexpected error: (SomeErrorType)` |

📈 Your log from 26 Nov already contains the first, third and fourth sequences.

💡 For extra tracing, add temporary `logger.info(...)` lines, such as hit counts or scores. **Never log question text, document text or keys**, and remove the extra lines afterwards.

### 9.3 Tests

| Diagram | Test | Proves |
|---|---|---|
| Ingestion (3) | `python -m src.vectorstore ingest data\sample_docs\acme_onboarding_guide.pdf`, then `count` | Records are stored, and the count matches |
| Duplicate (5.1) | Run the ingest command twice, then `count` | The count stays the same (upsert, not add) |
| Q&A (4), both branches | `python -m src.rag "How long do I have to submit expenses?"` and `python -m src.rag "What is the annual bonus policy?"` | An answer with sources. Then either "(No relevant chunks found, so the LLM was not called.)" (layer 1) or the refusal with no sources (layer 2) |
| Q&A at scale | `python -m eval.run_eval`, then read the `used_llm` and `refused` columns in `results.csv` | Which layer handled each question |
| Count (5.2) | Watch the sidebar number before and after processing | Runs on every rerun |
| Clear (5.3) | Click Clear knowledge base, then `python -m src.vectorstore count` | 0 chunks, from both the UI and the command line |
| Persistence (8.2, 7) | Stop and restart the app | Chunks remain; chat history is empty |
| Session lifetime (8.2) | Ask a question, then refresh the browser page | Checks the 🔎 provisional "refresh clears history" assumption |

### 9.4 What has already been observed vs what still needs checking

| Claim | Status |
|---|---|
| Ingestion stores 5 records with `id`, `source`, `page` | 📈 Seen in the log, the screenshot and `chroma.sqlite3` |
| Q&A takes both the model-called and threshold-refused branches | 📈 Seen in the log and `results.csv` |
| Duplicate upload keeps the count unchanged | 📈 Reported during the build (older settings) |
| Pages are numbered from 1 after the fix | **Not yet observed.** Needs the database rebuild (breakpoint at `vectorstore.py` 44, or `search` showing `p.3`) |
| Clear knowledge base resets the count to 0 | Not observed in this review. Run test 5.3 |
| Session history is lost on page refresh | 🔎 Provisional. Run the session-lifetime test |
| The temporary upload folder is deleted | 🔎 From Python's `TemporaryDirectory` behaviour; not observed |
