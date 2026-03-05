# Architecture & Tech Stack

## Architecture

```
User (Browser) → Next.js Frontend → Python FastAPI Backend
                                         │
                                         ├─→ LLM Provider (Gemini / Claude / GPT-4 / Ollama)
                                         ├─→ Image Provider (Gemini / Stability AI / DALL-E / Local SD)
                                         ├─→ Code Sandbox (validates + executes LLM-generated code)
                                         │     ├─ python-lottie → Lottie JSON / SVG
                                         │     ├─ Pillow → Sprite sheets (Epic 2)
                                         │     └─ Blender bpy → glTF / FBX (Epic 3)
                                         └─→ File Storage (characters + animations)
```

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | Next.js 15, React 19, TailwindCSS, shadcn/ui | Web UI |
| 2D Preview | @lottiefiles/dotlottie-react | Lottie player |
| 3D Preview | react-three-fiber + drei | WebGL viewer (Epic 3) |
| Backend | Python 3.11+, FastAPI, uvicorn | API server |
| LLM | litellm (multi-provider) | Code generation |
| Image Gen | Gemini / Stability AI / DALL-E | Character design |
| 2D Animation | python-lottie | Lottie JSON |
| Image Processing | Pillow, cairosvg | Sprites, conversion |
| 3D Animation | Blender headless bpy | glTF/FBX (Epic 3) |
| Task Queue | Celery + Redis | Async jobs (Epic 4) |

## LLM Providers (via litellm)

```env
# POC default (free):
LLM_MODEL=gemini/gemini-2.0-flash
GEMINI_API_KEY=your-key
```

| Provider | Model | Cost |
|----------|-------|------|
| Google Gemini | `gemini/gemini-2.0-flash` | **Free** |
| Groq | `groq/llama-3.3-70b-versatile` | Free tier |
| OpenAI | `openai/gpt-4o-mini` | ~$0.001/req |
| Anthropic | `anthropic/claude-haiku-4-5-20251001` | ~$0.003/req |
| Ollama (local) | `ollama/qwen2.5-coder:32b` | Free |

## Image Generation Providers

```env
IMAGE_PROVIDER=gemini
# or: stability, openai, local_sd
```

| Provider | Cost | Best For |
|----------|------|----------|
| Google Gemini | **Free** with Gemini key | POC default |
| Stability AI | Free tier (25/day) | Anime quality |
| DALL-E 3 | ~$0.04/image | Consistency |
| Local SD + LoRA | Free (GPU needed) | Best anime |

## Export Formats

| Format | Type | Editable In | Epic |
|--------|------|-------------|------|
| Lottie JSON | 2D vector | After Effects, LottieFiles, Figma | 1 |
| SVG (animated) | 2D vector | Inkscape, Illustrator, browsers | 1 |
| Sprite Sheet PNG+JSON | 2D frames | Unity, Phaser, Godot, Aseprite | 2 |
| glTF / GLB | 3D + anim | Blender, Three.js, Unity, Unreal | 3 |
| FBX | 3D + anim | Blender, Maya, Unity, Unreal | 3 |
