# Epic 1 — LLM Prompts (MVP Only)

## A. Character Image Generation Prompt

**File**: `shared/prompt-templates/character-design.md`

### Composition Pattern

```
User input: "a cat warrior with armor"
Style: "anime"

→ Composed prompt:
"Full body character design of an anime-style cat warrior wearing
armor, front view, standing in neutral pose, clean white background,
high quality, sharp lines, vibrant colors, suitable for animation"
```

### Style Modifiers

| Style | Added to prompt |
|-------|----------------|
| anime | "anime-style, cel-shaded, sharp lines, vibrant colors" |
| pixel_art | "pixel art, 32x32 resolution, retro game, limited colors" |
| chibi | "chibi, cute, large head, small body, kawaii" |
| cartoon | "cartoon, bold outlines, exaggerated features" |
| realistic | "semi-realistic, detailed shading, proportional" |

Always append: "white background, full body, front-facing, animation-ready"

---

## B. Lottie Animation Prompt

**File**: `shared/prompt-templates/lottie-system.md`

### System Prompt (abbreviated)

```
You are a character animation programmer using python-lottie.

RULES:
- Output ONLY Python code, no explanations
- Define create_animation() returning Animation
- Imports: lottie.*, math, random, colorsys only
- Default: 512x512, 60fps, 120 frames (2s)
- Focus on CHARACTER motion

CHARACTER ANIMATION PATTERNS:
- Walk: body bob, alternating legs, arm swing
- Idle: breathing (scale oscillation), weight shift
- Attack: wind-up → strike → follow-through
- Jump: squat → launch → apex → land

API REFERENCE:
[python-lottie classes, keyframes, shapes, fills]

EXAMPLES:
1. Idle breathing animation
2. Walk cycle
3. Jump with squash/stretch
4. Wave gesture
5. Attack slash
```

### 5 Example Prompts (must work end-to-end)

| # | Prompt | Tests |
|---|--------|-------|
| 1 | "character idle animation with breathing" | Scale oscillation |
| 2 | "character walk cycle" | Position + limb keyframes |
| 3 | "character jumping" | Y-position with easing |
| 4 | "character waving hand" | Rotation keyframes on arm |
| 5 | "character sword attack" | Multi-phase keyframes |

---

## C. SVG Animation Prompt

**File**: `shared/prompt-templates/svg-system.md`

```
You generate animated SVG XML for character actions.

RULES:
- Output ONLY valid SVG XML (<svg>...</svg>)
- Use <g> groups for body parts (head, body, left_arm, etc.)
- Animate with <animate> and <animateTransform>
- viewBox="0 0 512 512"
- Use transform-origin for joint rotation
```

---

## D. Action Presets (UI Quick-Select)

### Game Actions
| Action | Suggested Prompt |
|--------|-----------------|
| Idle | "idle animation, subtle breathing and weight shift" |
| Walk | "walk cycle, 8 frames, natural arm swing" |
| Run | "running animation, leaning forward, fast legs" |
| Jump | "jump animation, squat down then launch up, land with impact" |
| Attack | "melee attack, wind up and slash forward" |

### Expressive Actions
| Action | Suggested Prompt |
|--------|-----------------|
| Wave | "waving hand animation, friendly greeting" |
| Dance | "simple dance animation, rhythmic movement" |
| Laugh | "laughing animation, body shaking" |
| Celebrate | "celebration, arms up, small jump" |
| Think | "thinking pose, hand on chin, head tilt" |
