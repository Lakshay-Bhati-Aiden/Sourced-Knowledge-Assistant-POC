# 🚀 Getting Started: Run Sourced Yourself

**Sourced** is a knowledge assistant proof of concept (POC): it answers questions from your documents and shows the source of every answer.

This guide is for **anyone who wants to run this app on their own computer**: a recruiter, a teammate or a friend. You don't need to know the project. Follow the steps in order. It takes about 15–20 minutes the first time.

> **What you'll end up with:** a small web app, running on **your** computer, where you upload a document, ask questions in plain English, and get answers with the page they came from. When the answer isn't in the document, the app says so instead of guessing.

> **Tested on:** Windows with Python 3.12 (VS Code terminal / PowerShell). The macOS and Linux commands are the standard equivalents but **haven't been tested** for this project.

---

## Before you start

| You need | Why | Notes |
|---|---|---|
| **Python 3.12** | The app and its packages were tested with it | **Python 3.15 won't work**: a package the database needs (`onnxruntime`) doesn't support it yet. Other versions haven't been tested |
| **Git** (optional) | To download the code | You can download a ZIP instead (Step 1) |
| **An OpenAI API account with credit** | The app uses OpenAI to understand documents and write answers | Use **your own** account and key. A ChatGPT subscription doesn't include API credit. Add a small amount of credit (a few dollars is plenty) on the OpenAI developer platform |
| **Internet access** | To reach OpenAI | — |
| **A code editor** (optional) | To edit the `.env` file | VS Code is recommended. Any plain-text editor works |

**Cost:** you pay OpenAI directly for what you use. With the included sample document, each question costs a fraction of a cent. Set a monthly spending limit in your OpenAI billing settings to be safe.

**Privacy:** the app runs on your computer, but the text of the documents you process **and** your questions are sent to OpenAI to create embeddings and answers. **Use only public, sample or synthetic documents.** Never use confidential, company or client material. Nothing is sent to the author of this project.

---

## Step 1: Get the code

**Option A: with Git**

```
git clone https://github.com/Laksh-Bhati/Knwledge-Assistant.git
cd Knwledge-Assistant
```

**Option B: without Git**

1. Open the repository page on GitHub.
2. Click **Code → Download ZIP**.
3. Unzip it, then open a terminal **inside** the unzipped folder.

You should now be in the project folder. It contains `app.py`, `requirements.txt`, `.env.example` and the folders `src`, `eval` and `data`.

If GitHub says the page doesn't exist, the repository may be private or may have been renamed. Ask the owner for access or the current link.

---

## Step 2: Install Python 3.12 (skip if you have it)

Check first:

| Windows | macOS / Linux |
|---|---|
| `py -3.12 --version` | `python3.12 --version` |

If you see `Python 3.12.x`, go to Step 3. Otherwise:

- **Windows:** `winget install --id Python.Python.3.12 -e --source winget`, then close and reopen your terminal. Or download the Python **3.12.10** Windows installer from python.org (the last 3.12 release with a Windows installer) and tick **"Add python.exe to PATH"**.
- **macOS:** install Python 3.12 from python.org, or with Homebrew: `brew install python@3.12`.
- **Linux:** install Python 3.12 with your distribution's package manager, or from python.org.

You don't need to remove any other Python versions. They can live side by side.

---

## Step 3: Create and activate a virtual environment

A virtual environment is a private folder of packages just for this project, so nothing on your computer is affected.

| | Windows (PowerShell or Command Prompt) | macOS / Linux |
|---|---|---|
| Create (once) | `py -3.12 -m venv .venv` | `python3.12 -m venv .venv` |
| Activate (every new terminal) | `.venv\Scripts\activate` | `source .venv/bin/activate` |

When it's active, your terminal line starts with **`(.venv)`**. Check with `python --version`, which should show 3.12.x.

**Windows only:** if PowerShell says "running scripts is disabled", run this once, then activate again:

```
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

---

## Step 4: Install the packages

With `(.venv)` showing:

```
python -m pip install --upgrade pip
pip install -r requirements.txt
```

This takes 2–5 minutes. Then check:

```
python -c "import streamlit, openai, chromadb, pypdf, langchain_text_splitters, dotenv; print('All packages OK')"
```

You should see `All packages OK`.

---

## Step 5: Add your own OpenAI API key

1. **Create a key:** on the OpenAI developer platform, open **API keys** → **Create new secret key**. Copy it straight away, because it's shown only once.
2. **Create your `.env` file** from the template, **only if `.env` doesn't already exist**:

   | Windows | macOS / Linux |
   |---|---|
   | `copy .env.example .env` | `cp .env.example .env` |

3. **Open `.env`** in your editor and replace the placeholder so the single line reads:

   ```
   OPENAI_API_KEY=<paste-your-key-here>
   ```

   Replace `<paste-your-key-here>` (including the angle brackets) with your key. Don't add quotes or spaces. Save the file.

4. **Check that it loads:**

   ```
   python -m src.config
   ```

   You should see `OpenAI API key loaded successfully.`

5. **Check that OpenAI accepts it** (one tiny paid request):

   ```
   python -m src.embeddings
   ```

   You should see `✅ Each embedding has 1536 numbers` and three similarity scores.

🔒 **Keep your key private.** `.env` is excluded from Git, so it won't be uploaded if you commit. Never paste your key into chats, screenshots, issues or code. If it ever leaks, revoke it on the OpenAI platform and create a new one.

---

## Step 6: Start the app

```
streamlit run app.py
```

Your browser opens the app. If it doesn't, open the **Local URL** that the terminal prints (usually `http://localhost:8501`).

If Streamlit asks for your email the first time, just press **Enter** to skip.

---

## Step 7: Try it

1. In the left sidebar, click **Browse files** and choose the included sample: `data/sample_docs/acme_onboarding_guide.pdf`. It's a fictional company onboarding guide.
2. Click **Process documents**. You should see `acme_onboarding_guide.pdf: 5 chunk(s) added`, and **Chunks in knowledge base: 5**.
3. Ask these questions in the chat box:

| Question | What you should get |
|---|---|
| How long do I have to submit expenses? | Within 30 days, citing page 3 |
| Where do I collect my laptop? | The IT Service Desk on Floor 4, citing page 2 |
| What should I bring on my first day? | A government-issued photo ID, citing page 1 |
| How quickly does HR respond to questions? | Within 1 business day, citing page 4 |
| What is the annual bonus policy? | *"I couldn't find this in the provided documents."* (it isn't in the document) |

4. Click **📎 Sources** under an answer to see the exact passage and page the answer came from.

The answers are written by an AI model, so the wording can vary. The facts and page numbers should match.

**Other things to try**

- Upload your own **public** PDF or TXT file.
- Click **Clear knowledge base** to start over. ⚠️ This deletes every processed document from the app's database (your files on disk aren't touched).

---

## Step 8: Stop the app

Click the terminal running Streamlit and press **Ctrl + C**.

Next time, you only need two commands, from the project folder:

| Windows | macOS / Linux |
|---|---|
| `.venv\Scripts\activate` | `source .venv/bin/activate` |
| `streamlit run app.py` | `streamlit run app.py` |

Processed documents are remembered between runs (they're saved in a `chroma_db` folder the app creates). The chat history starts empty each time.

---

## Optional: run the built-in evaluation

The project includes 20 test questions that score the app (retrieval, answers, citations and correct refusals).

| Windows | macOS / Linux |
|---|---|
| `python -m src.vectorstore ingest data\sample_docs\acme_onboarding_guide.pdf` | `python -m src.vectorstore ingest data/sample_docs/acme_onboarding_guide.pdf` |
| `python -m eval.run_eval` | `python -m eval.run_eval` |

You'll see PASS/FAIL for each question and a six-line summary. Full details are written to `eval/results.csv`. The run costs well under one US cent.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `No suitable Python runtime found` or `python3.12: command not found` | Python 3.12 isn't installed. See Step 2 |
| Errors while installing packages on Python 3.15 | Use Python 3.12 (Steps 2–4) |
| `ModuleNotFoundError: No module named 'streamlit'` | The virtual environment isn't active. Activate it (Step 3), then re-run Step 4 if needed |
| `ModuleNotFoundError: No module named 'src'` | Run commands from the project folder, the one containing `app.py` |
| "running scripts is disabled" (Windows) | Run the `Set-ExecutionPolicy` command in Step 3 once |
| `python -m src.config` says the key wasn't found | Check that the file is named exactly `.env` (not `.env.txt`), contains `OPENAI_API_KEY=…` with no quotes or spaces, and sits in the project folder |
| "API key rejected" | The key is wrong or revoked. Create a new one, paste it into `.env`, save, close the terminal, open a new one, activate, and try again |
| "Rate limit reached or no API credit" | Add API credit on the OpenAI platform (a ChatGPT plan doesn't include it) |
| "Model not found" | OpenAI may have retired the model. Update `CHAT_MODEL` in `src/config.py` to a current model name |
| "Port 8501 is already in use" | Another copy is running. Stop it with Ctrl + C, or run `streamlit run app.py --server.port 8502` |
| "No text found in the document" | The file is empty, or it's a scanned image without real text. Scanned PDFs aren't supported |
| Sources show more chunks than expected after changing settings | Click **Clear knowledge base** and process the documents again |

---

## Showing it to other people (optional)

The simplest way is to **share your screen** while you use the app.

🔎 Streamlit also prints a **Network URL**, which other devices on the same network can sometimes open. Be careful with this:

- Anyone who opens it uses **your** OpenAI key and credit.
- Anyone who opens it can see and clear the knowledge base.
- Work or public networks may not allow it.

Only do this on a trusted home network, briefly, and with sample documents. Putting the app on the internet properly would need logins and secure key handling, which this proof of concept doesn't have.

---

## What's in the project

| Item | What it is |
|---|---|
| `app.py` | The web interface |
| `src/` | The application logic: loading, chunking, embeddings, database and answering |
| `eval/` | 20 test questions and the scoring script |
| `data/sample_docs/` | The fictional sample document |
| `.env.example` | The template for your API key file |
| `README.md` | Project overview and results |
| `APPLICATION_GUIDE.md` | Detailed explanation of how everything works |
| `ARCHITECTURE.md` | Diagrams of how the parts connect |
| `COMMANDS.md` | Every command, with what it does |

**Created on your computer when you run it** (never uploaded to Git): `.venv/` (packages), `.env` (your key), `chroma_db/` (processed documents) and `logs/` (event log).

---

**Disclaimer:** this is a learning project and proof of concept. It isn't production-ready software. It uses only a fictional sample document.
