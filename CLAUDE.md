# Text-to-Animation Character Studio

## Project Overview
A web tool that generates character animations from text descriptions. Users describe a character + action → AI generates editable animation files (Lottie, SVG, sprite sheets, glTF/FBX).

**Approach**: LLM code generation. An LLM writes Python animation code (python-lottie, Blender bpy) → safe sandbox execution → export editable files.

## Current State
- **Phase**: Pre-development (requirements complete, no code yet)
- **Active Epic**: Epic 1 (MVP) — not started
- **Next step**: Build `scripts/test-pipeline.py` to validate core pipeline

## Epic Roadmap

| Epic | Scope | Status |
|------|-------|--------|
| Epic 1: MVP | Character gen + Lottie/SVG animation + web UI | Not started |
| Epic 2: Sprites | Sprite sheets + multi-action packs for games | Planned |
| Epic 3: 3D | Blender 3D characters + rigging + glTF/FBX | Planned |
| Epic 4: Production | Async jobs, history, templates, deployment | Planned |

## Tech Stack
- **Frontend**: Next.js 15, React 19, TailwindCSS, shadcn/ui
- **Backend**: Python 3.11+, FastAPI, uvicorn
- **LLM**: litellm (multi-provider) — POC default: Google Gemini 2.0 Flash (free)
- **Image Gen**: Gemini / Stability AI / DALL-E (character design)
- **2D Animation**: python-lottie (Lottie JSON), SVG XML
- **3D Animation**: Blender headless bpy (Epic 3)
- **Preview**: @lottiefiles/dotlottie-react (2D), react-three-fiber (3D)

## Project Structure
```
text-2-anime-model/
├── requirements/              # Documentation
│   ├── README.md              # Roadmap
│   ├── architecture.md        # Tech stack, providers
│   ├── safety.md              # Code sandbox design
│   ├── epic-1-mvp/            # MVP: character + Lottie/SVG
│   │   ├── README.md          # Scope, user stories
│   │   ├── tasks.md           # Build tasks (T-1.1 to T-6.7)
│   │   ├── api-spec.md        # API endpoints
│   │   ├── prompts.md         # LLM system prompts
│   │   └── ui-flow.md         # UI wireframe
│   ├── epic-2-sprites/        # Sprite sheets (planned)
│   ├── epic-3-3d/             # 3D Blender (planned)
│   └── epic-4-production/     # Production polish (planned)
│
├── backend/                   # Python FastAPI (not yet created)
├── frontend/                  # Next.js app (not yet created)
├── shared/prompt-templates/   # LLM system prompts (not yet created)
├── scripts/                   # Pipeline test scripts (not yet created)
└── storage/                   # Generated outputs (gitignored)
```

## Key Architecture Decisions
- **LLM code gen, not pixel diffusion**: LLM generates python-lottie code that produces Lottie JSON. Output is deterministic, inspectable, and natively editable in professional tools.
- **Multi-provider via litellm**: Switch LLM with one env var (`LLM_MODEL=gemini/gemini-2.0-flash`).
- **Sandboxed execution**: LLM-generated code is AST-validated (import whitelist, pattern blocklist) then run in subprocess with 10s timeout and 256MB memory limit.
- **Character-first flow**: Users create/upload a character, then generate animations for it. Supports anime, pixel art, chibi, cartoon, realistic styles.

## Commands
```bash
# Backend (not yet set up)
cd backend && pip install -e ".[dev]" && uvicorn app.main:app --reload

# Frontend (not yet set up)
cd frontend && npm install && npm run dev

# Pipeline test (not yet created)
python scripts/test-pipeline.py
```

## Environment Variables
```env
# LLM (required — free)
LLM_MODEL=gemini/gemini-2.0-flash
GEMINI_API_KEY=your-key              # https://aistudio.google.com/apikey

# Image generation (uses same Gemini key by default)
IMAGE_PROVIDER=gemini

# Optional alternative providers
# ANTHROPIC_API_KEY=
# OPENAI_API_KEY=
# STABILITY_API_KEY=
```

## Requirements Docs
- Full requirements: `requirements/` folder
- MVP tasks: `requirements/epic-1-mvp/tasks.md`
- API spec: `requirements/epic-1-mvp/api-spec.md`
- Safety design: `requirements/safety.md`
