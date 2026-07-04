# 🌙 Dream Architect

**A multi-agent AI system that transforms your dreams into psychological insights, stories, visual art prompts, and long-term pattern analysis.**

Built for the [Google × Kaggle AI Agents Intensive 2026 Capstone](https://www.kaggle.com/competitions/vibecoding-agents-capstone-project) · Track: Freestyle

[![Kaggle Notebook](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?style=flat&logo=kaggle)](https://www.kaggle.com/code/ayushman1sharma/dream-architect-multi-agent-ai-dream-analysis-sys)
[![YouTube Demo](https://img.shields.io/badge/YouTube-Demo-FF0000?style=flat&logo=youtube)](https://www.youtube.com/@ayushmansharma668)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10+-blue?style=flat&logo=python)](https://python.org)
[![Gemini 3.1 Flash Lite](https://img.shields.io/badge/Gemini-3.1%20Flash%20Lite-4285F4?style=flat&logo=google)](https://aistudio.google.com)
---

## What it does

You describe a dream in plain language. Four specialized AI agents work together to give you:

| Agent | What it produces |
|---|---|
| 🔮 **Symbolism Agent** | Psychological analysis of every symbol in your dream, grounded in Jungian psychology |
| 📖 **Story Agent** | Your dream rewritten as a beautiful 3-paragraph short story |
| 🎨 **Art Prompt Agent** | 3 ready-to-use image generation prompts (cinematic, surrealist, anime style) |
| 🧠 **Memory Agent** | Cross-dream pattern analysis that grows smarter with every entry |

All four outputs are assembled by an **Orchestrator Agent** using the A2A (Agent-to-Agent) communication pattern and rendered as a rich HTML report inside the Kaggle notebook.

---

## Demo
> *"I was driving a super-cool futuristic car on a wide empty highway at night, 
> dressed in a suit, feeling like the hero of the moment — sky shining, cool and 
> breezy, lights all around. Then I reached a wedding venue and saw my deceased 
> maternal uncle, fully fit and fine, interacting with everyone. The moment my 
> mind recalled he was no longer alive — I woke up."*

**Watch the full demo →** [YouTube](https://www.youtube.com/@ayushmansharma668)

**Run it yourself →** [Kaggle Notebook](https://www.kaggle.com/code/ayushman1sharma/dream-architect-multi-agent-ai-dream-analysis-sys)

---

## Architecture

```
User Dream Input (plain text)
         │
         ▼
┌─────────────────────────┐
│    Orchestrator Agent   │  coordinates pipeline, handles A2A handoffs
└─────────┬───────────────┘
          │
    ┌─────┴──────────────────────────────────────┐
    │                                             │
    ▼                                             ▼
┌──────────────────┐                   ┌──────────────────┐
│  Symbolism Agent │                   │   Memory Agent   │
│  symbols, theme, │                   │  reads journal,  │
│  tone, insight   │                   │  finds patterns  │
└────────┬─────────┘                   └──────────────────┘
    passes theme+tone       passes symbols
    ▼                            ▼
┌──────────────┐      ┌──────────────────┐
│  Story Agent │      │ Art Prompt Agent │
│  3-paragraph │      │ 3 image prompts  │
│  narrative   │      │ (3 art styles)   │
└──────┬───────┘      └────────┬─────────┘
       │                       │
       └──────────┬────────────┘
                  ▼
       ┌──────────────────────┐
       │  Combined Dream      │
       │  Report (HTML)       │
       └──────────┬───────────┘
                  │
                  ▼
       ┌──────────────────────┐
       │  Dream Journal       │  ← long-term memory, persists all entries
       └──────────────────────┘
```

---

## Course concepts demonstrated

This project was built as part of the Google × Kaggle AI Agents Intensive 2026 and demonstrates:

- **Multi-agent architecture** — 1 Orchestrator + 4 specialist sub-agents
- **A2A communication** — theme, tone, and symbols passed between agents as structured data
- **Tool use** — structured JSON outputs used as inter-agent interfaces
- **Long-term memory** — dream journal persists across sessions, Memory Agent reads full history
- **Session context** — full journal history injected into each Memory Agent call
- **Observability** — per-agent execution log with timing, session ID, and input tracking

---

## Tech stack

- **Model:** Gemini 3.5 Flash Lite
- **SDK:** `google-genai` (Google's unified GenAI SDK)
- **Platform:** Kaggle Notebooks (runs entirely in browser, no local setup needed)
- **Output:** Custom HTML report rendered inline

---

## How to run

### Option 1 — Kaggle Notebook (recommended, no setup)

1. Go to the [Kaggle Notebook](https://www.kaggle.com/code/ayushman1sharma)
2. Click **Copy & Edit**
3. Add your Gemini API key: click the 🔒 lock icon → Add secret → Name: `GEMINI_API_KEY`
4. **Run All** cells
5. Edit `YOUR_DREAM` in Cell 7 with your own dream and re-run

### Option 2 — Local

```bash
git clone https://github.com/ayushman1sharma/dream-architect
cd dream-architect
pip install google-genai
```

Set your API key:
```bash
export GEMINI_API_KEY=your_key_here
```

Get a free Gemini API key at [aistudio.google.com](https://aistudio.google.com).

Then open `dream_architect.py` and run it. Edit the `YOUR_DREAM` variable at the bottom with your own dream.

---

## Sample output

```
🌙 DREAM ARCHITECT — Orchestrator Starting
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📍 Step 1/4 — Symbolism Analysis
  🤖 Symbolism Agent is thinking...
  ✅ Symbolism Agent done in 7.61s

📍 Step 2/4 — Story Generation
  🤖 Story Agent is thinking...
  ✅ Story Agent done in 6.29s

📍 Step 3/4 — Art Prompt Generation
  🤖 Art Prompt Agent is thinking...
  ✅ Art Prompt Agent done in 8.45s

📍 Step 4/4 — Memory & Pattern Analysis
  🤖 Memory/Pattern Agent is thinking...
  ✅ Memory/Pattern Agent done in 1.45s

✅ All agents completed in 23.8s
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

The final output is a full HTML report with dark theme, symbol cards, a short story, image prompts, pattern insights, and an agent execution trace.

---

## Project structure

```
dream-architect/
├── dream_architect.py     # Complete single-file implementation
├── README.md
└── LICENSE
```

---

## About

Built by **AYUSHMAN SHARMA** — developer, builder, lifelong learner.

- 🎥 YouTube: [@ayushmansharma668](https://www.youtube.com/@ayushmansharma668)
- 💼 LinkedIn: [AYUSHMAN SHARMA](https://www.linkedin.com/in/ayushman-sharma-9b0a1029a)
- 📊 Kaggle: [ayushman1sharma](https://www.kaggle.com/ayushman1sharma)

---

## License

MIT — free to use, fork, and build on.
