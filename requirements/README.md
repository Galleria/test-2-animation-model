# Requirements - Text-to-Animation Character Studio

## Project Summary

A web tool where users describe a character + action in text → AI generates an editable animation file.

**Approach**: LLM code generation (not pixel diffusion). LLM writes Python animation code → safe execution → export.

## Epic Roadmap

| Epic | Scope | Status |
|------|-------|--------|
| **[Epic 1: MVP](epic-1-mvp/)** | Character gen + Lottie/SVG animation + web UI | Not started |
| **[Epic 2: Sprites](epic-2-sprites/)** | Sprite sheets + multi-action packs for game dev | Planned |
| **[Epic 3: 3D](epic-3-3d/)** | Blender 3D characters + rigging + glTF/FBX | Planned |
| **[Epic 4: Production](epic-4-production/)** | Async jobs, history, templates, deployment | Planned |

## Shared References

| File | Contents |
|------|----------|
| [architecture.md](architecture.md) | System architecture & tech stack (all epics) |
| [safety.md](safety.md) | Code execution sandbox design (all epics) |
