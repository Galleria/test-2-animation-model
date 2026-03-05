# Epic 1 — API Specification (MVP Only)

Base URL: `http://localhost:8000/api/v1`

---

## Character Endpoints

### POST /api/v1/character/generate

Generate character image from text.

```json
// Request
{
  "description": "anime cat warrior with silver armor",
  "style": "anime",
  "image_provider": "gemini"
}

// Response 201
{
  "character_id": "chr_a1b2c3d4",
  "status": "generating",
  "created_at": "2026-03-05T10:30:00Z"
}
```

| Field | Type | Required | Default |
|-------|------|----------|---------|
| `description` | string | Yes | - |
| `style` | `"anime"` `"pixel_art"` `"chibi"` `"cartoon"` `"realistic"` | No | `"anime"` |
| `image_provider` | string | No | from env |

### POST /api/v1/character/upload

Upload existing character image. `multipart/form-data`.

| Field | Type | Required |
|-------|------|----------|
| `file` | PNG/SVG/JPG | Yes |
| `name` | string | No |

```json
// Response 201
{
  "character_id": "chr_e5f6g7h8",
  "status": "ready",
  "image_url": "/api/v1/character/chr_e5f6g7h8/image"
}
```

### GET /api/v1/character/{character_id}

Get character details.

```json
// Response 200
{
  "character_id": "chr_a1b2c3d4",
  "description": "anime cat warrior with silver armor",
  "style": "anime",
  "status": "ready",
  "image_url": "/api/v1/character/chr_a1b2c3d4/image"
}
```

### GET /api/v1/character/{character_id}/image

Returns the character image file (PNG).

---

## Animation Endpoints

### POST /api/v1/generate

Generate animation for a character.

```json
// Request
{
  "prompt": "walk cycle, smooth movement",
  "character_id": "chr_a1b2c3d4",
  "format": "lottie",
  "model": "gemini/gemini-2.0-flash",
  "options": {
    "width": 512,
    "height": 512,
    "fps": 60,
    "duration": 2.0
  }
}

// Response 201
{
  "job_id": "job_x1y2z3",
  "status": "generating_code"
}
```

| Field | Type | Required | Default |
|-------|------|----------|---------|
| `prompt` | string | Yes | - |
| `character_id` | string | No | null (abstract animation) |
| `format` | `"lottie"` or `"svg"` | Yes | - |
| `model` | string | No | from env |
| `options.*` | various | No | 512x512, 60fps, 2.0s |

### GET /api/v1/status/{job_id}

Poll job status.

```json
// Response 200
{
  "job_id": "job_x1y2z3",
  "status": "completed",
  "progress": 1.0,
  "format": "lottie",
  "character_id": "chr_a1b2c3d4",
  "generated_code": "from lottie.objects...",
  "preview_url": "/api/v1/export/job_x1y2z3/preview",
  "error": null
}
```

Status values: `"queued"` → `"generating_code"` → `"validating"` → `"executing"` → `"completed"` | `"failed"`

### GET /api/v1/export/{job_id}

Download animation file.

| Format | Content-Type | Filename |
|--------|-------------|----------|
| lottie | `application/json` | `animation.json` |
| svg | `image/svg+xml` | `animation.svg` |

### GET /api/v1/export/{job_id}/preview

Returns animation data inline for browser preview (no file download).

---

## Errors

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Forbidden import: os"
  }
}
```

| Status | Code |
|--------|------|
| 400 | `INVALID_REQUEST` |
| 404 | `JOB_NOT_FOUND` / `CHARACTER_NOT_FOUND` |
| 422 | `VALIDATION_FAILED` |
| 429 | `RATE_LIMITED` |
| 500 | `EXECUTION_FAILED` / `LLM_ERROR` / `IMAGE_GEN_ERROR` |
