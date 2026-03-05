# Epic 1 — Build Tasks

## Step 1: Validate Pipeline (Day 1-2)

| Task | File | Description |
|------|------|-------------|
| T-1.1 | `scripts/test-character.py` | Test character image generation via Gemini API |
| T-1.2 | `scripts/test-pipeline.py` | Test LLM → code → validate → execute → Lottie JSON |

**Exit criteria**: Both scripts run successfully and produce output files.

## Step 2: Backend Core (Days 3-5)

| Task | File | Description |
|------|------|-------------|
| T-2.1 | `backend/app/main.py` | FastAPI app with CORS |
| T-2.2 | `backend/app/config.py` | Pydantic settings (LLM_MODEL, API keys, storage path) |
| T-2.3 | `backend/app/core/llm_client.py` | litellm wrapper: load system prompt, call LLM, extract code |
| T-2.4 | `backend/app/core/image_client.py` | Multi-provider image generation (Gemini/Stability/DALL-E) |
| T-2.5 | `backend/app/core/code_executor.py` | AST validation + subprocess sandbox execution |
| T-2.6 | `backend/app/models/schemas.py` | Pydantic request/response models |
| T-2.7 | `backend/app/storage/local.py` | Local file storage for characters + jobs |

## Step 3: Generators (Days 5-7)

| Task | File | Description |
|------|------|-------------|
| T-3.1 | `backend/app/generators/character_generator.py` | Text → compose prompt → image gen → store |
| T-3.2 | `backend/app/generators/lottie_generator.py` | Orchestrate: LLM call → validate → execute → Lottie JSON |
| T-3.3 | `backend/app/generators/svg_generator.py` | LLM generates animated SVG XML |
| T-3.4 | `shared/prompt-templates/character-design.md` | Character image generation prompt |
| T-3.5 | `shared/prompt-templates/lottie-system.md` | Lottie animation code gen prompt with 5 examples |
| T-3.6 | `shared/prompt-templates/svg-system.md` | SVG animation prompt |

## Step 4: API Endpoints (Days 7-8)

| Task | File | Description |
|------|------|-------------|
| T-4.1 | `backend/app/api/v1/character.py` | POST /character/generate, POST /character/upload, GET /character/{id} |
| T-4.2 | `backend/app/api/v1/generate.py` | POST /generate (animation) |
| T-4.3 | `backend/app/api/v1/status.py` | GET /status/{job_id} |
| T-4.4 | `backend/app/api/v1/export.py` | GET /export/{job_id}, GET /export/{job_id}/preview |
| T-4.5 | `backend/app/api/router.py` | Aggregate all v1 routes |

## Step 5: Frontend (Days 9-12)

| Task | File | Description |
|------|------|-------------|
| T-5.1 | `frontend/` | Next.js + TailwindCSS + shadcn/ui init |
| T-5.2 | `frontend/lib/types.ts` | Shared TypeScript types |
| T-5.3 | `frontend/lib/api-client.ts` | Typed fetch wrapper for backend |
| T-5.4 | `frontend/components/character/character-input.tsx` | Text input + file upload + style selector |
| T-5.5 | `frontend/components/character/character-preview.tsx` | Show generated character image |
| T-5.6 | `frontend/hooks/use-character.ts` | Character generation state management |
| T-5.7 | `frontend/components/animation/prompt-input.tsx` | Action prompt + format selector + action presets |
| T-5.8 | `frontend/hooks/use-generation.ts` | POST /generate + poll /status |
| T-5.9 | `frontend/components/animation/lottie-preview.tsx` | DotLottie player with controls |
| T-5.10 | `frontend/components/animation/code-viewer.tsx` | Show generated code (read-only) |
| T-5.11 | `frontend/components/animation/export-panel.tsx` | Download Lottie JSON / SVG buttons |
| T-5.12 | `frontend/app/page.tsx` | Main page: Character → Animation → Export flow |
| T-5.13 | `frontend/app/layout.tsx` | App layout with header |

## Step 6: Integration & Testing (Days 13-14)

| Task | Description |
|------|-------------|
| T-6.1 | End-to-end test: generate character → animate → download Lottie |
| T-6.2 | End-to-end test: upload character → animate → download SVG |
| T-6.3 | Test 10 different character + action combinations |
| T-6.4 | Open exported Lottie in LottieFiles.com → verify editable |
| T-6.5 | Open exported SVG in browser + Inkscape → verify editable |
| T-6.6 | Safety test: prompts attempting code injection → verify blocked |
| T-6.7 | Test with different LLM providers (Gemini, at least one other) |

## File Tree (MVP only)

```
text-2-anime-model/
├── backend/
│   ├── pyproject.toml
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   ├── router.py
│   │   │   └── v1/
│   │   │       ├── __init__.py
│   │   │       ├── character.py
│   │   │       ├── generate.py
│   │   │       ├── status.py
│   │   │       └── export.py
│   │   ├── core/
│   │   │   ├── __init__.py
│   │   │   ├── llm_client.py
│   │   │   ├── image_client.py
│   │   │   └── code_executor.py
│   │   ├── generators/
│   │   │   ├── __init__.py
│   │   │   ├── character_generator.py
│   │   │   ├── lottie_generator.py
│   │   │   └── svg_generator.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   └── schemas.py
│   │   └── storage/
│   │       ├── __init__.py
│   │       └── local.py
│   └── tests/
│       ├── __init__.py
│       └── test_code_executor.py
│
├── frontend/
│   ├── package.json
│   ├── next.config.ts
│   ├── tailwind.config.ts
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── ui/
│   │   ├── character/
│   │   │   ├── character-input.tsx
│   │   │   ├── character-preview.tsx
│   │   │   └── style-selector.tsx
│   │   └── animation/
│   │       ├── prompt-input.tsx
│   │       ├── lottie-preview.tsx
│   │       ├── code-viewer.tsx
│   │       └── export-panel.tsx
│   ├── hooks/
│   │   ├── use-character.ts
│   │   └── use-generation.ts
│   └── lib/
│       ├── api-client.ts
│       └── types.ts
│
├── shared/
│   └── prompt-templates/
│       ├── character-design.md
│       ├── lottie-system.md
│       └── svg-system.md
│
├── scripts/
│   ├── test-character.py
│   └── test-pipeline.py
│
├── storage/                    # gitignored
├── .env.example
└── .gitignore
```
