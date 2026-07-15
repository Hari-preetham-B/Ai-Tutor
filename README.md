# 🧠 AI Tutor

An intelligent full-stack AI tutoring application that helps students learn through personalized conversations, knowledge graph visualisation, and persistent memory across sessions.

Built as a group project by **Bade Hari Preetham** and **DE9856**.

---

## ✨ Features

- 🤖 **AI-powered tutoring** — Conversational learning via OpenRouter (GPT-4, Claude, Mistral)
- 🕸️ **Knowledge graph visualisation** — Concept relationships mapped using networkx + pyvis
- 🧠 **Persistent memory** — MemBrain API remembers past sessions for continuity
- 📊 **Interactive charts** — Learning progress visualised with Plotly
- 🗄️ **Database backed** — Supabase PostgreSQL for storing user data and sessions
- ☁️ **Split cloud deployment** — Frontend on Vercel, Backend on Render

---

## 🏗️ Architecture
┌─────────────────────────────┐        ┌──────────────────────────────┐
│        FRONTEND             │        │          BACKEND             │
│      (Vercel)               │◄──────►│         (Render)             │
│                             │  HTTP  │                              │
│  Streamlit UI               │        │  FastAPI REST API            │
│  networkx + pyvis graphs    │        │  OpenRouter LLM routing      │
│  Plotly charts              │        │  MemBrain memory API         │
└─────────────────────────────┘        │  Supabase PostgreSQL         │
└──────────────────────────────┘

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Streamlit, networkx, pyvis, Plotly |
| Backend | FastAPI, Uvicorn |
| Database | Supabase (PostgreSQL) |
| AI / LLM | OpenRouter (GPT-4, Claude, Mistral), MemBrain |
| Deployment | Vercel (frontend), Render (backend) |
| Packaging | uv, pyproject.toml |

---

## 📁 Project Structure
Ai-Tutor/
├── frontend/               # Streamlit app (deployed on Vercel)
│   └── app.py
├── backend/                # FastAPI server (deployed on Render)
│   └── main.py
├── docs/                   # Documentation and design notes
├── .gitignore
├── pyproject.toml          # Modern Python packaging (uv)
├── requirements.txt
├── runtime.txt
├── vercel.json             # Vercel deployment config
├── vercel-build.sh         # Vercel build script
├── render.yaml             # Render deployment config
└── README.md

---

## ⚙️ Local Setup

### Prerequisites
- Python 3.11+
- [uv](https://github.com/astral-sh/uv) (recommended) or pip
- Supabase account
- OpenRouter API key
- MemBrain API key

### 1. Clone the repo

```bash
git clone https://github.com/Hari-preetham-B/Ai-Tutor.git
cd Ai-Tutor
```

### 2. Install dependencies

```bash
# Using uv (recommended)
uv sync

# Or using pip
pip install -r requirements.txt
```

### 3. Set up environment variables

Create a `.env` file in the root:

```env
OPENAI_API_KEY=your_openrouter_api_key
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_anon_key
MEMBRAIN_API_KEY=your_membrain_api_key
BACKEND_URL=http://localhost:8000
```

### 4. Run the backend

```bash
cd backend
uvicorn main:app --reload --port 8000
```

### 5. Run the frontend

```bash
cd frontend
streamlit run app.py
```

Open `http://localhost:8501` in your browser.

---

## 🚀 Deployment

| Service | Platform | Config file |
|---------|----------|-------------|
| Frontend | Vercel | `vercel.json` |
| Backend | Render | `render.yaml` |

Environment variables must be set in both Vercel and Render dashboards. Never commit your `.env` file.

---

## 🔮 Future Improvements

- [ ] Quiz generation based on conversation history
- [ ] Multi-subject learning paths
- [ ] Student progress dashboard for teachers
- [ ] Offline mode with local LLM (Ollama)
- [ ] Mobile-responsive UI

---

## 👥 Contributors

| Name | GitHub |
|------|--------|
| Bade Hari Preetham | [@Hari-preetham-B](https://github.com/Hari-preetham-B) |
| DE9856 | [@DE9856](https://github.com/DE9856) |

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
