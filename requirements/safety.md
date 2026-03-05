# Code Execution Safety (All Epics)

LLM-generated Python code is executed on the server. Three safety layers:

## Layer 1: AST Validation

Before execution, parse the code AST and check:

**Allowed imports** (whitelist):
- `lottie`, `lottie.objects.*`, `lottie.utils.*`
- `math`, `json`, `random`, `colorsys`, `copy`
- `PIL`, `PIL.Image`, `PIL.ImageDraw` (Epic 2)
- `bpy`, `bmesh`, `mathutils` (Epic 3)

**Blocked patterns**:
- System: `import os`, `import sys`, `import subprocess`, `import shutil`
- Network: `import socket`, `import requests`, `import urllib`
- I/O: `open(`, `exec(`, `eval(`, `__import__`
- Introspection: `getattr(`, `setattr(`

**Function contract**: Code must define `create_animation()` returning an Animation object.

## Layer 2: Subprocess Isolation

```python
subprocess.run(
    ["python", "-c", code],
    timeout=10,           # 10 second limit
    capture_output=True,
    cwd=temp_dir,         # isolated directory
)
```

Limits: 10s timeout, 256MB memory, no network, temp dir only.

## Layer 3: Output Validation

- Valid JSON (for Lottie)
- Required fields present
- Size < 10MB
- No embedded scripts (SVG)

## Retry Strategy

Failed code → send error back to LLM → retry up to 3x → show error to user.
