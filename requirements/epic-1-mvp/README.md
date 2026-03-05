# Epic 1: MVP — Character Generation + Lottie/SVG Animation

## Goal
User describes a character and an action → gets an animated Lottie/SVG file they can edit.

## User Stories

- **US-1.1**: As a user, I can describe a character in text and get a generated character image
- **US-1.2**: As a user, I can upload my own character image instead
- **US-1.3**: As a user, I can pick an art style (anime, pixel art, chibi, cartoon)
- **US-1.4**: As a user, I can describe an action (walk, idle, attack, wave, etc.) and get an animation
- **US-1.5**: As a user, I can preview the animation in my browser
- **US-1.6**: As a user, I can see the generated code
- **US-1.7**: As a user, I can download the animation as Lottie JSON or SVG
- **US-1.8**: As a user, I can switch LLM provider (Gemini, Claude, GPT-4, Ollama)

## Deliverables

| # | Deliverable | Details |
|---|-------------|---------|
| 1 | Character generation API | Text → character image via AI image gen |
| 2 | Character upload API | Upload PNG/SVG/JPG |
| 3 | Animation generation API | Character + action → Lottie/SVG via LLM code gen |
| 4 | Code sandbox | Safe execution of LLM-generated Python code |
| 5 | Web UI | Two-step flow: Character → Animation → Export |
| 6 | Lottie export | Editable .json file |
| 7 | SVG export | Editable animated .svg file |

## Scope Boundaries

**In scope:**
- Character image generation (single view, front-facing)
- Lottie animation via python-lottie
- SVG animation via direct XML generation
- Simple web UI with preview + download
- Multi-LLM provider support

**Out of scope (later epics):**
- Sprite sheets (Epic 2)
- 3D models / Blender (Epic 3)
- Async job queue (Epic 4)
- History / templates (Epic 4)
- Multi-view character sheets
- Character consistency across frames

## Files

| Doc | Contents |
|-----|----------|
| [tasks.md](tasks.md) | Step-by-step build tasks |
| [api-spec.md](api-spec.md) | API endpoints for MVP |
| [prompts.md](prompts.md) | LLM system prompts for character + animation |
| [ui-flow.md](ui-flow.md) | UI wireframe and user flow |
