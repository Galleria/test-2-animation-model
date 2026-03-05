# Epic 2: Sprite Sheets + Game-Ready Output

## Goal
Generate sprite sheets with character animation frames for game engines (Unity, Godot, Phaser).

## User Stories

- **US-2.1**: As a game dev, I can generate a sprite sheet for any character action
- **US-2.2**: As a game dev, I can configure frame size, column count, and frame count
- **US-2.3**: As a game dev, I can download a ZIP with sprite sheet PNG + JSON metadata
- **US-2.4**: As a game dev, I can generate a multi-action pack (walk + idle + attack) in one export
- **US-2.5**: As a user, I can preview the sprite sheet with frame-by-frame playback in browser

## Scope

**New features:**
- Render Lottie/SVG frames to individual PNGs
- Pack frames into grid sprite sheet with Pillow
- Generate JSON metadata (frame coords, timing) compatible with Phaser/Unity
- ZIP packaging (PNG + JSON + individual frames)
- Canvas-based sprite preview component
- Multi-action generation: batch multiple animations for one character
- Action preset packs (RPG set, platformer set, etc.)

**New files:**
- `backend/app/generators/sprite_generator.py`
- `frontend/components/animation/sprite-preview.tsx`
- `shared/prompt-templates/sprite-animation.md`

**Dependencies on Epic 1:**
- Character generation/upload
- LLM code generation pipeline
- Code executor sandbox

## Export Format

```
spritesheet.zip
├── spritesheet.png       # Grid of all frames
├── spritesheet.json      # Frame metadata (Phaser/Unity compatible)
└── frames/               # Individual PNGs
    ├── frame_001.png
    ├── frame_002.png
    └── ...
```
