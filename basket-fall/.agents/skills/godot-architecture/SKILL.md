---
name: godot-architecture
description: Architectural patterns and scene organization for scalable Godot 4 projects.
---

# Godot Architecture Standards

## Scene Organization

- Scenes are organized by function, not by type
- Subfolders created only when a feature has 3+ related scenes

```
scenes/
├── core/             # Core systems (main, loading screen)
├── ui/               # UI scenes (menus, HUD, dialogs)
├── entities/         # Player, NPCs, interactive objects
└── environments/     # Level/world scenes
```

## Dependency Rule

- Scenes should only reference scripts, resources, and child scenes
- Avoid circular scene dependencies
- Autoloads should not depend on scene-specific scripts

## Composition Over Inheritance

- Use `@onready var _component := $ComponentName` for composition
- Prefer scene instancing (`preload()` + `instantiate()`) over inheritance
- Use `class_name` only when a type needs to be referenced across files

## Resource-Driven Architecture

- Configuration data lives in `.tres` resources, not in scripts
- Resource types are custom classes extending `Resource`
- Resources can be shared across scenes and modified at runtime
