---
name: performance
description: Performance profiling, optimization targets, and best practices for this project.
---

# Performance Standards

## Targets
- **FPS:** 60 (capped), 30 minimum on target hardware
- **Draw calls:** < 500 per frame
- **Memory:** < 1 GB RAM usage
- **Load times:** < 5 seconds for initial load

## Optimization Rules

### General
- Profile before optimizing — use Godot's built-in profiler
- Cache expensive queries (node paths, resource lookups)
- Avoid `get_node()` in hot paths — use `@onready`
- Pool frequently created/freed objects

### 3D Rendering
- Use LODs for distant objects
- Merge static meshes where possible
- Limit real-time shadows to essential objects
- Use occlusion culling

### Script Performance
- Avoid `_process()` when `_physics_process()` suffices
- Use `Input.is_action_just_pressed()` over checking every frame
- Prefer arrays over dictionaries for iteration
- Use typed arrays for performance (`PackedVector3Array`, etc.)

### Asset Budget
- Textures: 2048x2048 max, use VRAM-compressed formats
- Audio: Ogg Vorbis for music, WAV for SFX
- Models: < 50k tris per character
