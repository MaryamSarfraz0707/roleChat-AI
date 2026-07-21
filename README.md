# 💬 Persona Chatbot — Groq + Streamlit

A minimalistic, personality-restricted AI chatbot built with **Streamlit** and the **Groq API**. Pick a persona, pick a model, and chat — each persona strictly stays within its own topic and politely refuses anything outside its scope.

---

## ✨ Features

- **5 topic-restricted personalities** — Math Teacher, Doctor, Travel Guide, Chef, Tech Support
- **Strict scope enforcement** — each persona refuses off-topic questions via an explicit system prompt, no silent persona-switching
- **Selectable Groq models** — `llama-3.1-8b-instant`, `openai/gpt-oss-120b`, `qwen/qwen3.6-27b`
- **Live streaming responses** — replies appear token-by-token, not all at once
- **Session memory** — remembers the current conversation via `st.session_state`
- **Clean error handling** — friendly messages for missing/invalid keys, rate limits, and unavailable models
- **Modern, minimal UI** — custom typography, rounded chat bubbles, persona accent colors, no default Streamlit chrome

---

## 🗂 Project Structure

```
roleChat-AI/
├── app.py               # the entire application
├── requirements.txt     # streamlit, groq, python-dotenv
├── .gitignore           # keeps .env and venv out of Git
└── .env                 # your local Groq API key — NEVER committed
```

---

## 🔧 Requirements

- Python 3.9+
- A free [Groq API key](https://console.groq.com) (Sign up → **API Keys** → **Create API Key**)

---

## 🚀 Run It Locally

**1. Clone or download this project, then open a terminal in it:**

```bash
cd roleChat-AI
```

**2. Create and activate a virtual environment:**

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

**3. Install dependencies:**

```bash
pip install -r requirements.txt
```

**4. Add your Groq API key.** Create a file named `.env` in the project root (same folder as `app.py`) containing:

```
GROQ_API_KEY=gsk_your_real_key_here
```

No quotes, no spaces around `=`. This file is already listed in `.gitignore`, so it will never be pushed to GitHub.

**5. Run the app:**

```bash
streamlit run app.py
```

Streamlit will open the app automatically at `http://localhost:8501`. If it doesn't, open that URL manually.

---

## 🧠 How to Use It

1. Use the **sidebar** to pick a **Model** and a **Personality** — both are strict dropdowns, not free text.
2. Type a question in the chat box at the bottom.
3. Ask something outside the chosen persona's scope (e.g. asking the Chef a math question) to see it politely decline instead of answering.
4. Switching personas clears the conversation and starts fresh with the new persona's instructions — this is intentional, so personas never blend together.
5. Use **Clear conversation** in the sidebar to reset the current chat at any time.

---

## ⚙️ Configuration Reference

| Setting | Value | Why |
|---|---|---|
| `temperature` | `0.7` | Balanced — natural, non-repetitive replies without wandering off-script |
| `top_p` | `1.0` | No nucleus trimming; paired with a moderate temperature for natural variety |
| `max_completion_tokens` | `1024` | Enough for a full chat reply while capping runaway generations |
| Personality enforcement | System prompt + explicit refusal rules | The system prompt defines role, scope, allowed topics, and refusal behavior; it's resent with every request so the persona never drifts |

All of these are defined as constants near the top of `app.py` (`MODELS`, `TEMPERATURE`, `TOP_P`, `MAX_COMPLETION_TOKENS`) — change them there if you want to experiment.

> **Model note:** `llama-3.1-8b-instant` is scheduled by Groq to be shut down on **August 16, 2026**. When that date passes, swap it out for `openai/gpt-oss-20b` in the `MODELS` dictionary in `app.py` — it's a one-line change.

---

## ☁️ Deploying to Streamlit Community Cloud

**1. Push the project to GitHub:**

```bash
git init
git add app.py requirements.txt .gitignore
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/roleChat-AI.git
git push -u origin main
```

Run `git status` before committing and confirm `.env` never appears in the list — it should be silently ignored.

**2. Go to** [share.streamlit.io](https://share.streamlit.io) **and sign in with GitHub.**

**3. Click "Create app"**, then select:
   - Repository: `<your-username>/roleChat-AI`
   - Branch: `main`
   - Main file path: `app.py`

**4. Add your secret.** Since `.env` files aren't deployed to the cloud, add your key in Streamlit Cloud's own Secrets manager instead — either under **Advanced settings** before deploying, or afterward via **⋮ → Settings → Secrets**:

```toml
GROQ_API_KEY = "gsk_your_real_key_here"
```

**5. Click Deploy.** Streamlit Cloud installs `requirements.txt` and launches the app — this takes 1–3 minutes.

**6. Test the public URL** the same way you tested it locally.

**7. Updating later:** just `git push` new commits to `main` — Streamlit Cloud auto-redeploys within a minute or two.

---

## 🛠 Troubleshooting

| Problem | Fix |
|---|---|
| `streamlit: command not found` | Virtual environment isn't activated |
| `ModuleNotFoundError` | Run `pip install -r requirements.txt` inside the active venv |
| "No Groq API key found" locally | `.env` missing, misnamed, or malformed — must be exactly `GROQ_API_KEY=your_key` |
| "No Groq API key found" on Streamlit Cloud | Secret not saved in the Cloud dashboard, or key name misspelled there |
| 401 error | API key is wrong or revoked — regenerate it in the Groq console |
| 429 error | Groq's rate limit was hit — wait a moment or switch models |
| "Model not available" / 404 | The selected model was deprecated by Groq — check [console.groq.com/docs/models](https://console.groq.com/docs/models) and swap it in `MODELS` |
| Works locally but not after deploying | Almost always a Secrets mismatch on Streamlit Cloud, or a file that never got pushed — check `git status` |
| `.env` visible on GitHub | Treat the key as compromised: regenerate it immediately in the Groq console, then `git rm --cached .env` and confirm `.gitignore` includes `.env` |

---

## 🔒 Security Notes

- Your Groq API key lives only in `.env` locally and in Streamlit Cloud's Secrets manager in production — it is never hardcoded in `app.py` and never committed to Git.
- `.gitignore` already excludes `.env` and `venv/` from version control.
- If a key is ever accidentally exposed (e.g. committed to a public repo), regenerate it in the Groq console right away — removing it from a later commit doesn't erase it from Git history.

---

## 📚 Tech Stack

- [Streamlit](https://streamlit.io) — UI framework
- [Groq](https://groq.com) — fast LLM inference API
- [python-dotenv](https://pypi.org/project/python-dotenv/) — loads `.env` into environment variables locally
