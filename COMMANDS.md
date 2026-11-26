# ⌨️ Sourced: Knowledge Assistant (POC): Command Reference

> Every command you need for this project, grouped by task.
> **Companion files:** `APPLICATION_GUIDE.md` (explanations), `ARCHITECTURE.md` (diagrams) and `GETTING_STARTED.md` (setup steps for other people, including macOS/Linux).
> Checked against the project files on **26 Nov 2026**.

---

## How to use this reference

**Operating system and shell:** Windows, in the **VS Code terminal**, which uses **PowerShell** by default. Every command here works in PowerShell. Where Command Prompt (cmd) behaves differently, it's noted.

**Where to run, as used in the tables:**

| Label | Meaning | How to check |
|---|---|---|
| **Root** | The project folder | The terminal path ends in `\Knwledge-Assistant` |
| **Root + venv** | The project folder, with the virtual environment active | The line also starts with `(.venv)` |
| **Any** | Any folder | — |

**Placeholders** are written in angle brackets, such as `<your-file>`. **Replace the whole thing, brackets included**, with your own value. Never type real secrets into this file or any command you share.

**Labels:** ✅ = used in this project during the build. 💡 = recommended, not used yet.

---

## Quick start: daily workflow

```
.venv\Scripts\activate
streamlit run app.py
```

Use the app in your browser, then press **Ctrl + C** in the terminal to stop it.

---

## 1. Python version checks

| Command | What it does | Where · shell | Expected result | Safety |
|---|---|---|---|---|
| `python --version` ✅ | Shows the Python version the terminal is using | Any · PowerShell/cmd | Without venv: your system default (3.15.x on your computers). With venv: **3.12.x** | None |
| `py --list` ✅ | Lists every Python installed on Windows | Any · PowerShell/cmd | Both 3.15 and 3.12 listed | None |
| `py -3.12 --version` ✅ | Checks that Python 3.12 specifically is installed | Any · PowerShell/cmd | `Python 3.12.10` | None |
| `python -c "import sys; print(sys.version); print(sys.executable)"` | Shows the version **and** which Python program is running | Root + venv · PowerShell/cmd | 3.12.x and a path ending in `\.venv\Scripts\python.exe` | None. It doesn't show secrets |
| `winget install --id Python.Python.3.12 -e --source winget` ✅ | Installs Python 3.12 next to any other versions | Any · PowerShell/cmd | Installs. Then close and reopen VS Code | Installs software. On a managed or work computer, check that you're allowed to first |

**Why 3.12?** ChromaDB needs `onnxruntime`, which had no Python 3.15 version (checked 26 Nov 2026). Your project's `.venv` uses **3.12.10**.

---

## 2. Virtual environment

| Command | What it does | Where · shell | Expected result | Safety |
|---|---|---|---|---|
| `py -3.12 -m venv .venv` ✅ | Creates a private Python 3.12 environment in a `.venv` folder | Root · PowerShell/cmd | A `.venv` folder appears | Re-running it over an existing `.venv` is usually harmless. Never commit `.venv` (it's in `.gitignore`) |
| `.venv\Scripts\activate` ✅ | Turns the environment on for **this terminal** | Root · PowerShell/cmd | `(.venv)` at the start of the line | None. Needed in **every new terminal** |
| `deactivate` | Turns the environment off | Root + venv · PowerShell/cmd | `(.venv)` disappears | None |
| `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` | Lets your Windows account run local scripts such as the activation script | Any · **PowerShell only** | No output. Activation then works | Changes a security setting **for your user only**. Run it once, and only if activation shows "running scripts is disabled" |

**In VS Code (not a command):** press **Ctrl + Shift + P** → **Python: Select Interpreter** → choose the one showing `.venv`.

---

## 3. Dependencies

| Command | What it does | Where · shell | Expected result | Safety |
|---|---|---|---|---|
| `python -m pip install --upgrade pip` ✅ | Updates pip, Python's package installer | Root + venv | "Successfully installed pip-…" or "already satisfied" | Only affects `.venv` |
| `pip install -r requirements.txt` ✅ | Installs the six pinned packages and their supporting packages | Root + venv | First time: lots of output, 2–5 minutes. Later: every line "Requirement already satisfied" | Only affects `.venv`. **Check `(.venv)` first**, or packages go into your system Python |
| `python -c "import streamlit, openai, chromadb, pypdf, langchain_text_splitters, dotenv; print('All packages OK')"` ✅ | Checks that every package imports | Root + venv | `All packages OK` | None |
| `pip show streamlit` | Shows one package's installed version | Root + venv | `Version: 1.67.0` (for example) | None |
| `pip list` | Lists every installed package and version | Root + venv | A long list | None |
| `pip freeze` | Prints every package in `name==version` form | Root + venv | 100+ lines | **Don't** redirect it into `requirements.txt` (`pip freeze > requirements.txt`). That would replace your six readable pins with 100+ lines |

**Pinned versions** in `requirements.txt` ✅: `streamlit==1.67.0`, `openai==3.59.0`, `chromadb==1.5.9`, `pypdf==7.1.1`, `langchain-text-splitters==1.2.0`, `python-dotenv==1.2.4`.

---

## 4. API key and configuration

| Command | What it does | Where · shell | Expected result | Safety |
|---|---|---|---|---|
| `copy .env.example .env` | Creates `.env` from the template | Root · PowerShell/cmd | A `.env` file appears | ⚠️ **In PowerShell this overwrites an existing `.env` without asking**, which would replace your real key with the placeholder. Only run it when `.env` doesn't exist yet |
| `python -m src.config` ✅ | Checks the key loads and starts with `sk-` (no API call) | Root + venv | `OpenAI API key loaded successfully.` | Never prints the key |
| `python -c "from dotenv import load_dotenv; import os; load_dotenv(override=True); v=os.getenv('OPENAI_API_KEY',''); print('length:', len(v), '| starts with sk-:', v.startswith('sk-'), '| has spaces:', ' ' in v)"` | Checks the key's **format** without showing it | Root + venv | A length of about 50+, `starts with sk-: True`, `has spaces: False` | Prints only the length and True/False. Never change it to print `v` |
| `python -m src.embeddings` ✅ | **Real API call**: proves OpenAI accepts the key | Root + venv | `✅ Each embedding has 1536 numbers` and three similarity scores | Costs a tiny fraction of a cent |
| `git check-ignore -v .env` | Proves Git ignores `.env` | Root | A line like `.gitignore:2:.env  .env` | If it prints **nothing**, stop: Git isn't ignoring your key file |

🔒 Edit `.env` only in VS Code (Notepad can save it as `.env.txt`). The format is `OPENAI_API_KEY=<your-key>`, with no quotes or spaces. Never paste the key into chats or screenshots. If it leaks, revoke it on the OpenAI platform and create a new one.

---

## 5. Pipeline test commands (one step at a time)

All run from **Root + venv**, in PowerShell or cmd.

| Command | What it does | Expected result | Safety |
|---|---|---|---|
| `python -m src.loader data\sample_docs\acme_onboarding_guide.pdf` ✅ | Reads the PDF page by page | `Loaded 4 page(s) from acme_onboarding_guide.pdf`, then `--- Page 1 …` to `--- Page 4 …` | Local only |
| `python -m src.chunker data\sample_docs\acme_onboarding_guide.pdf` | Splits the pages into chunks with your settings | `✅ 4 page(s) -> 5 chunk(s) (size=800, overlap=200)` | Local only |
| `python -m src.chunker data\sample_docs\acme_onboarding_guide.pdf <size> <overlap>` | Tries other settings without editing code. **Placeholders:** whole numbers, e.g. `200 50` | More chunks with smaller sizes | Local only. Overlap must be smaller than size |
| `python -m src.vectorstore ingest data\sample_docs\acme_onboarding_guide.pdf` ✅ | Load → chunk → embed → store | `✅ Stored 5 chunk(s). Total in knowledge base: 5` | Sends chunk text to OpenAI (tiny cost) |
| `python -m src.vectorstore count` ✅ | Counts stored chunks | `Chunks in knowledge base: 5` | No API call |
| `python -m src.vectorstore search "<question>"` ✅ | Shows the closest chunks with scores and pages | e.g. for "How long do I have to submit expenses?": `#1  score=…  (acme_onboarding_guide.pdf, p.3)` (after the rebuild) | Sends the question to OpenAI (tiny cost). Keep the quotes |
| `python -m src.rag "<question>"` ✅ | The full pipeline in the terminal: answer plus sources | An answer with `[1]` and a Sources list, **or** the refusal sentence | One embedding call, plus maybe one chat call |

`<question>`: type your question inside the double quotes, for example `"What is the annual bonus policy?"`.

---

## 6. Run the app

| Command / key | What it does | Where · shell | Expected result | Safety |
|---|---|---|---|---|
| `streamlit run app.py` ✅ | Starts the web app | Root + venv | The browser opens the app (by default at `http://localhost:8501`) | Local only. Other computers can't reach it |
| **Ctrl + C** | Stops the app | The terminal running Streamlit | The prompt returns | None |
| `streamlit run app.py --server.port 8502` | Starts the app on a different port | Root + venv | The app opens at `http://localhost:8502` | Use when the default port is "already in use" |
| `code .` | Opens the current folder in VS Code | Root · PowerShell/cmd | A VS Code window opens | None |

**Restart the app** after changing `.env` (it's read once, at start) and, to be safe, after changing files in `src/`.

---

## 7. Evaluation

All run from **Root + venv**.

| Command | What it does | Expected result | Safety |
|---|---|---|---|
| `python -m src.vectorstore count` | Confirms the knowledge base isn't empty | `Chunks in knowledge base: 5` | No API call |
| `python -m eval.run_eval` ✅ | Runs the 20 test questions | `Running 20 questions (chunk=800/200, top_k=5, min_score=0.3)`, 20 PASS/FAIL lines, the six-line summary, `Detailed results saved to results.csv` | About 60 small API calls, well under $0.01. **Overwrites** `eval/results.csv` |
| `python -c "import csv; [print(r['question'], '| score:', r['top_score'], '| refused:', r['refused'], '| used_llm:', r['used_llm']) for r in csv.DictReader(open('eval/results.csv', encoding='utf-8')) if r['passed'] != 'True']"` | Lists only the questions that failed | One line per failure, or nothing if all passed | Read-only |
| `code eval\results.csv` | Opens the detailed results in VS Code | The CSV opens | Read-only unless you edit it |

---

## 8. ⚠️ Database reset (deletes stored data)

> ### ⚠️ WARNING: these steps permanently delete every stored chunk
>
> - They delete **all** chunks, vectors and metadata in the `knowledge_base` collection.
> - **There is no undo.** You rebuild by ingesting your documents again, which costs a tiny embedding fee.
> - **Stop the app first** (Ctrl + C), so the database files aren't in use.
> - Your documents in `data\sample_docs\` are **not** touched.

**When you need it:** after the page-number fix, after changing `CHUNK_SIZE`, `CHUNK_OVERLAP` or `EMBEDDING_MODEL`, or when the chunk count is higher than one upload creates.

| Step | Command | What it does | Where · shell | Expected result |
|---|---|---|---|---|
| 1 | Ctrl + C | Stops the app | Streamlit's terminal | The prompt returns |
| 2 | `python -c "from src.vectorstore import clear_collection; clear_collection()"` | ⚠️ **Deletes the whole collection** (same as the app's Clear knowledge base button) | Root + venv · PowerShell/cmd | No output |
| 3 | `python -m src.vectorstore count` | Confirms it's empty | Root + venv | `Chunks in knowledge base: 0` |
| 4 | `python -m src.vectorstore ingest data\sample_docs\acme_onboarding_guide.pdf` | Rebuilds from the PDF | Root + venv | `✅ Stored 5 chunk(s). Total in knowledge base: 5` |
| 5 | `python -m src.vectorstore search "How long do I have to submit expenses?"` | Checks pages after the fix | Root + venv | Result `#1` shows `p.3` |

**If step 3 doesn't show 0:** `clear_collection()` hides errors. Make sure no app or terminal is using the database, then repeat step 2. As a **last resort**, with the app stopped, delete the `chroma_db` folder in File Explorer. It's recreated automatically, and it's ignored by Git.

---

## 9. Git: inspect (read-only, safe to run any time)

All run from **Root**, in PowerShell or cmd. None of these change your files.

| Command | What it does | Expected result |
|---|---|---|
| `git status` ✅ | Shows your branch, sync state and changed or untracked files | e.g. `On branch main … Your branch is up to date with 'origin/main'`, then any changes |
| `git status --ignored` | Also lists ignored files | `.env`, `.venv/`, `chroma_db/`, `logs/` under "Ignored files" |
| `git log --oneline --graph -15` | The last 15 commits as a tree | Latest first. Today it's `3a3ea05 Delete RAG-01 directory` |
| `git show --stat <commit-id>` | What one commit changed. **Placeholder:** a short ID from `git log`, e.g. `3ce423a` | The files and line counts changed |
| `git diff` | Unstaged changes, line by line | Lines starting `-` were removed, `+` were added. Press `q` to exit |
| `git diff --staged` | Changes already added for the next commit | Same format |
| `git diff <file>` | Changes in one file, e.g. `src/loader.py` | Today: line 11 gains `, start=1` |
| `git branch -vv` | Your branch and what it tracks | `* main 3a3ea05 [origin/main] …` |
| `git remote -v` | Shows the GitHub address | `origin  https://github.com/Laksh-Bhati/Knwledge-Assistant …` |
| `git fetch` | Downloads GitHub's latest commit records. **Doesn't change your files or branch** | No output, or a list of updated branches. Then `git status` shows ahead/behind |
| `git ls-files` | Lists every tracked file | 23 files today. No `.env`, `.venv`, `chroma_db` or `logs` |
| `git check-ignore -v .env .venv/ chroma_db/ logs/app.log` | Shows the `.gitignore` rule for each path | One line per path |
| `git log --all --full-history -- .env` | Searches every commit for `.env` | **No output.** Any output means the key file was committed: revoke the key |

Safety: `git remote -v` shows your repository address. Don't share it if the repository is private.

---

## 10. Git: commit and sync with GitHub

All run from **Root**, in PowerShell or cmd.

| Command | What it does | Expected result | Safety |
|---|---|---|---|
| `git config --global user.name "<Your Name>"` ✅ | Sets the name on your commits (once per computer) | No output | Use your personal details. **Placeholder** |
| `git config --global user.email "<your-personal-email>"` ✅ | Sets the email on your commits | No output | Use your GitHub email. **Placeholder** |
| `git clone <repository-url> [<folder-name>]` | Copies the repository from GitHub. **Placeholders:** e.g. `https://github.com/Laksh-Bhati/Knwledge-Assistant.git`; the folder name is optional | A new folder with the project | Doesn't include `.env`, `.venv` or `chroma_db`. Recreate those (see the Application Guide, 8.3–8.5) |
| `git add <file> [<file> …]` | Stages specific files for the next commit | No output | The safest way to stage |
| `git add .` ✅ | Stages **everything** changed in the folder | No output | Run `git status` straight after and check `.env` isn't listed |
| `git restore --staged <file>` | Unstages a file. **Doesn't change its contents** | No output | Safe |
| `git commit -m "<message>"` ✅ | Saves the staged changes as a commit | `[main abc1234] <message>` and a file count | Check `git status` first |
| `git commit --no-edit` | Finishes a merge using Git's default message | A merge commit is created | Only when `git status` says you're still merging |
| `:wq` then Enter (in Vim) ✅ | Saves and closes the merge-message editor | Back at the terminal | Press **Esc** first |
| `git pull --no-rebase origin main` ✅ | Downloads and **merges** GitHub's new commits | "Already up to date", or a merge (maybe with an editor) | If it reports conflicts, resolve them. Don't delete files to make the error go away |
| `git push` | Uploads your commits to GitHub | `main -> main` | If rejected, pull first. **Never force-push by default** |
| `git push -u origin main` ✅ | The first push, which links your branch to GitHub | As above | The same rule about rejections |
| `git rm --cached <file>` | **Stops tracking** a file but keeps it on disk | `rm '<file>'` | Commit afterwards. It doesn't remove the file from past commits |
| `git rm <file>` | Deletes a file from the project **and** your disk, e.g. `docs/screenshots/Doc-Uploaded.png` | `rm '<file>'` | ⚠️ Deletes the file from your disk. It stays in Git history and can be restored from it |

**Suggested commits for today's pending work** (from `APPLICATION_GUIDE.md` 11.8):

```
git add src/loader.py eval/questions.csv eval/results.csv docs/screenshots
git commit -m "Fix zero-based page numbers; refresh evaluation results and screenshots"

git add src/config.py app.py requirements.txt .env.example APPLICATION_GUIDE.md ARCHITECTURE.md COMMANDS.md GETTING_STARTED.md
git status
git commit -m "Rename app to Sourced; pin dependencies, absolute database path, .env.example and documentation"

git add README.md
git commit -m "Update README with current settings and evaluation results"

git pull --no-rebase origin main
git push
```

**Don't use these as a default fix.** They can destroy work:

| Command | Why it's dangerous |
|---|---|
| `git push --force` | Overwrites commits on GitHub |
| `git reset --hard` | Throws away uncommitted changes |
| `git clean -fd` | Deletes untracked files, which could include your new docs |
| Deleting the `.git` folder | Loses all history |

They exist for rare situations. Ask before using one.

---

## 11. Troubleshooting

| Symptom | Diagnose with | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'streamlit'` (or another package) ✅ | `python -c "import sys; print(sys.executable)"` | The path doesn't contain `.venv`: run `.venv\Scripts\activate`, then `pip install -r requirements.txt` |
| `'streamlit' is not recognized` | Is `(.venv)` showing? | `.venv\Scripts\activate` |
| "running scripts is disabled" when activating | — | `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` (once, PowerShell) |
| `No suitable Python runtime found` ✅ | `py --list` | `winget install --id Python.Python.3.12 -e --source winget` |
| winget: `msstore … certificate did not match` ✅ | — | Add `--source winget` to the install command |
| `ModuleNotFoundError: No module named 'src'` | `python -c "import os; print(os.getcwd())"` | Run from the project root. `app.py` must be outside `src` |
| `FileNotFoundError: File not found: …` ✅ | `python -c "from pathlib import Path; [print(repr(f.name)) for f in Path('data/sample_docs').iterdir()]"` | Use the exact file name it prints |
| A command prints `Commands: ingest <file> \| search "question" \| count` ✅ | `python -c "import src.rag as r; print(r.__file__); print(hasattr(r, 'answer_question'))"` | You ran `src.vectorstore` by mistake, or `rag.py` contains the wrong code |
| `❌ API key rejected` ✅ | The safe key-format check in Section 4 | Fix `.env`, close the terminal (trash-can icon), open a new one, activate, try again. Still failing: create a new key |
| `❌ Rate limit or no credit` | OpenAI platform → Billing | Add API credit. A ChatGPT plan doesn't include API credit |
| `❌ Model not found` | `src/config.py` line 19 | Update `CHAT_MODEL` to a current model name |
| Citations one page too low ✅ | `python -m src.vectorstore search "How long do I have to submit expenses?"` | Shows `p.2`: the database predates the fix. Do the reset in Section 8 |
| The sidebar shows more chunks than one upload creates (e.g. 9) ✅ | `python -m src.vectorstore count` | Leftover chunks from older settings. Do the reset in Section 8 |
| "Port 8501 is already in use" | — | Stop the old app (Ctrl + C in its terminal), or `streamlit run app.py --server.port 8502` |
| The app doesn't show code changes | — | Save the file, then click **Rerun** in the app, or restart it |
| `! [rejected] main -> main (fetch first)` ✅ | `git status`, `git fetch` | `git pull --no-rebase origin main`, then `git push` |
| An editor opens during `git pull` ✅ | — | Vim: Esc, `:wq`, Enter. VS Code: save and close the tab |
| `git status`: "You have unmerged paths" | `git status` lists the files | Open each file, keep the right content, remove the `<<<<<<<`, `=======` and `>>>>>>>` markers, `git add <file>`, then `git commit` |
| `git status`: "still merging" | — | `git commit --no-edit` |
| "Author identity unknown" | — | The two `git config --global` commands in Section 10 |
| `.env` appears in `git status` | `git check-ignore -v .env` | **Don't commit.** Check that `.gitignore` contains a line `.env`. If it was ever committed, revoke the key first |
