# Speakeasy

A communication-coaching app that gives beginners one clear, specific,
evidence-based point of feedback per session — never generic tips, never
empty praise.

See `Speakeasy_Project_Documentation.md` for the full vision, design
principles, and roadmap.

## Project structure

```
speakeasy/
├── backend/
│   ├── main.py             # FastAPI app with the /chat endpoint
│   ├── profile_store.py    # Persistent user-profile storage (JSON files for now)
│   ├── profiles/           # Auto-created — one JSON file per user (gitignored)
│   └── requirements.txt
├── frontend/
│   └── index.html          # Minimal test UI (plain HTML/JS for v1)
└── README.md
```

## Running it locally

### 1. Backend

```bash
cd backend
pip install -r requirements.txt --break-system-packages
export GROQ_API_KEY=your_key_here
uvicorn main:app --reload
```

Get a free Groq API key at [console.groq.com](https://console.groq.com) —
no credit card required. This project runs on Groq's free tier
(`llama-3.3-70b-versatile`), which is rate-limited but sufficient for
solo prototyping. Check current limits at
[console.groq.com/docs/rate-limits](https://console.groq.com/docs/rate-limits)
before any real launch.

This starts the API at `http://127.0.0.1:8000`. Check it's alive:

```bash
curl http://127.0.0.1:8000
```

### 2. Frontend

Just open `frontend/index.html` directly in a browser (double-click it,
or use a simple local server). It's already pointed at
`http://127.0.0.1:8000/chat`.

## Current status

**Week 1-2** — Core loop:
- [x] Backend skeleton with a working `/chat` endpoint
- [x] LLM call wired up with the mentor system prompt
- [x] Minimal frontend chat interface
- [x] Hardcoded daily topic (one fixed topic for now — rotation comes later)
- [ ] Manual testing of the full loop (do this before moving on)

**Week 3-4** — Persistent memory:
- [x] `profile_store.py` — loads/saves a per-user JSON profile
- [x] A second LLM call summarizes each exchange into a compact
      structure (`focus_area`, `win`, `topic`, etc.) instead of storing
      the raw transcript — this is what solves the token-limit problem
      long-term
- [x] The mentor prompt now receives the user's profile as context, so
      it can reference real history (streak, recurring weak spots,
      past wins)
- [x] Frontend shows a simple profile bar (streak, sessions, current
      focus) and persists a `user_id` in the browser via `localStorage`
- [ ] Test that the profile genuinely improves feedback quality across
      multiple real sessions — not just that it runs without errors

Next up: Week 5-6 — UI polish and daily topic rotation. This is also
the natural point to consider migrating the frontend to React, once
there's more real UI state (profile, topic list, history) to manage.

## Notes

- No database or user accounts yet — this is a single-session prototype
  to validate the mentor feedback loop feels right before adding memory.
- Never commit your `GROQ_API_KEY` — use an environment variable or
  a `.env` file (add `.env` to `.gitignore` once you set up git).