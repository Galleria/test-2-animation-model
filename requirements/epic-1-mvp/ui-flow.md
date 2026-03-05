# Epic 1 — UI Flow

## Main Page: Two-Step Creation Flow

```
┌─────────────────────────────────────────────────────────┐
│  Text-to-Animation Studio                               │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  STEP 1: CHARACTER                                      │
│  ┌─────────────────────────────────────────────────┐   │
│  │                                                 │   │
│  │  [Tab: Generate]  [Tab: Upload]                 │   │
│  │                                                 │   │
│  │  Describe your character:                       │   │
│  │  ┌─────────────────────────────────────────┐   │   │
│  │  │ anime cat warrior with silver armor     │   │   │
│  │  └─────────────────────────────────────────┘   │   │
│  │                                                 │   │
│  │  Style: [Anime ▼]  Provider: [Gemini ▼]        │   │
│  │                                                 │   │
│  │  [Generate Character]                           │   │
│  │                                                 │   │
│  │  ┌──────────┐                                   │   │
│  │  │          │  ← Generated character preview    │   │
│  │  │  (image) │                                   │   │
│  │  │          │                                   │   │
│  │  └──────────┘                                   │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  STEP 2: ANIMATION (appears after character is ready)   │
│  ┌─────────────────────────────────────────────────┐   │
│  │                                                 │   │
│  │  What should the character do?                  │   │
│  │  ┌─────────────────────────────────────────┐   │   │
│  │  │ walk cycle, smooth natural movement     │   │   │
│  │  └─────────────────────────────────────────┘   │   │
│  │                                                 │   │
│  │  Quick actions:                                 │   │
│  │  [Idle] [Walk] [Run] [Jump] [Attack] [Wave]    │   │
│  │                                                 │   │
│  │  Format: [Lottie ▼]  LLM: [Gemini Flash ▼]    │   │
│  │                                                 │   │
│  │  [Generate Animation]                           │   │
│  │                                                 │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  RESULT (appears after animation is ready)              │
│  ┌──────────────────────┬──────────────────────────┐   │
│  │                      │                          │   │
│  │   Animation Preview  │   Generated Code         │   │
│  │   ┌──────────────┐  │   ┌────────────────────┐ │   │
│  │   │              │  │   │ from lottie...      │ │   │
│  │   │   (Lottie    │  │   │ def create_anim(): │ │   │
│  │   │    Player)   │  │   │   anim = ...       │ │   │
│  │   │              │  │   │   ...               │ │   │
│  │   └──────────────┘  │   └────────────────────┘ │   │
│  │   [▶ Play] [⏸ Pause]│                          │   │
│  │                      │                          │   │
│  ├──────────────────────┴──────────────────────────┤   │
│  │  Export:  [Download Lottie JSON]  [Download SVG] │   │
│  └──────────────────────────────────────────────────┘   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## UI States

### Character Step
| State | Display |
|-------|---------|
| Empty | Text input + upload tab + style picker |
| Generating | Loading spinner + "Generating character..." |
| Ready | Character image preview + "Continue to animation" |
| Error | Error message + "Try again" button |

### Animation Step
| State | Display |
|-------|---------|
| Hidden | Not shown until character is ready |
| Ready | Action input + quick action buttons + format picker |
| Generating | Progress bar + status ("Generating code..." → "Executing...") |
| Completed | Animation preview + code viewer + export buttons |
| Failed | Error message + generated code (if any) + "Retry" button |

## Components Map

```
page.tsx
├── character-input.tsx        # Tab: Generate / Upload
│   ├── style-selector.tsx     # Art style dropdown
│   └── (file upload zone)     # Upload tab
├── character-preview.tsx      # Shows generated/uploaded image
├── prompt-input.tsx           # Action description + presets
│   └── (quick action buttons) # Idle, Walk, Run, etc.
├── lottie-preview.tsx         # DotLottie player
├── code-viewer.tsx            # Generated code display
└── export-panel.tsx           # Download buttons
```
