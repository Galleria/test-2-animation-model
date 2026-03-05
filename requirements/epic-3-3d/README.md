# Epic 3: 3D Character Animation

## Goal
Generate 3D animated characters exportable as glTF/FBX for Blender, Unity, and Unreal.

## User Stories

- **US-3.1**: As a game dev, I can generate a 3D character mesh from text
- **US-3.2**: As a game dev, I can get a rigged character with skeleton
- **US-3.3**: As a game dev, I can generate skeletal animations (walk, idle, attack)
- **US-3.4**: As a user, I can preview the 3D model with orbit controls in browser
- **US-3.5**: As a game dev, I can download glTF or FBX files for use in game engines

## Scope

**New features:**
- Blender headless integration (Docker container)
- LLM generates bpy Python scripts for 3D creation
- Character mesh generation from primitives
- Armature rigging with bones (spine, arms, legs)
- Skeletal animation (keyframed bone transforms)
- glTF/FBX export
- Three.js 3D preview with orbit controls

**New files:**
- `backend/app/generators/blender_generator.py`
- `backend/Dockerfile.blender`
- `frontend/components/animation/three-preview.tsx`
- `shared/prompt-templates/blender-system.md`

**Dependencies on Epic 1:**
- Character description pipeline
- LLM code generation
- Code executor (extended for bpy)
