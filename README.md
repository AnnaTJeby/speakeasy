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
│   ├── main.py            # FastAPI app with the /chat endpoint
│   └── requirements.txt
├── frontend/
│   └── index.html         # Minimal test UI (plain HTML/JS for v1)
└── README.md
```

## Running it locally

### 1. Backend

```bash
cd backend
pip install -r requirements.txt --break-system-packages
export ANTHROPIC_API_KEY=your_key_here
uvicorn main:app --reload
```

This starts the API at `http://127.0.0.1:8000`. Check it's alive:

```bash
curl http://127.0.0.1:8000
```

### 2. Frontend

Just open `frontend/index.html` directly in a browser (double-click it,
or use a simple local server). It's already pointed at
`http://127.0.0.1:8000/chat`.

## Current status: Week 1-2 (per the roadmap)

- [x] Backend skeleton with a working `/chat` endpoint
- [x] LLM call wired up with the mentor system prompt
- [x] Minimal frontend chat interface
- [ ] Manual testing of the full loop
- [ ] Hardcoded daily topic rotation (currently one fixed topic)

Next up: Week 3-4 — persistent user-profile memory, so the mentor
remembers what you struggled with across sessions instead of starting
fresh each time.

## Notes

- No database or user accounts yet — this is a single-session prototype
  to validate the mentor feedback loop feels right before adding memory.
- Never commit your `ANTHROPIC_API_KEY` — use an environment variable or
  a `.env` file (add `.env` to `.gitignore` once you set up git).