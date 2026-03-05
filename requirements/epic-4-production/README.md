# Epic 4: Production Polish

## Goal
Make the tool production-ready with async processing, persistence, and collaboration features.

## User Stories

- **US-4.1**: As a user, long animations don't block my browser (async jobs)
- **US-4.2**: As a user, I see real-time progress while animations generate
- **US-4.3**: As a user, I can refine an animation ("make the walk bouncier")
- **US-4.4**: As a user, I can save and reuse characters across sessions
- **US-4.5**: As a user, I can browse my generation history
- **US-4.6**: As a user, I can start from curated templates
- **US-4.7**: As a game dev, I can generate full action packs in one click

## Scope

**New features:**
- Celery + Redis async job queue
- WebSocket real-time progress updates
- SQLite/PostgreSQL database for persistence
- Refinement API: iterate on previous generations
- Character library: save/reuse characters
- Template gallery: pre-built character + animation combos
- Action pack generation (all game actions in one batch)
- Docker Compose full stack deployment

**Dependencies:**
- All previous epics
