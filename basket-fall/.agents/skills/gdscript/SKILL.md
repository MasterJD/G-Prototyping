---
name: gdscript
description: GDScript coding standards, patterns, and best practices for this project.
---

# GDScript Standards

## Naming Conventions

| Category | Convention | Example |
|---|---|---|
| Script files | snake_case | `player_controller.gd` |
| Classes (class_name) | PascalCase | `class_name PlayerController` |
| Functions/methods | snake_case | `func move_player():` |
| Variables | snake_case | `var player_speed := 10.0` |
| Constants | UPPER_SNAKE_CASE | `const MAX_SPEED := 100.0` |
| Signals | snake_case | `signal player_died` |
| Signal connections | snake_case | `_on_player_died` |
| Enums | PascalCase | `enum GameState` |
| Enum values | UPPER_SNAKE_CASE | `GameState.MENU` |
| Node names | PascalCase | `%PlayerSprite` |
| Export variables | snake_case | `@export var damage := 10` |
| Private members | snake_case, prefix `_` | `var _health := 100` |
| @onready | snake_case, prefix `_` | `@onready var _sprite := $Sprite2D` |

## File Organization

```
scripts/
├── autoloads/          # Singleton scripts
├── components/         # Reusable node components
├── lib/                # Utility libraries
├── resources/          # Custom resource types
├── states/             # State machine states
└── ui/                 # UI-related scripts
```

## Coding Standards

- One class per file (exception: small tightly-coupled helpers)
- Maximum line length: 120 characters
- Use typed variables where possible (`var health: int`)
- Prefer `@export` over hardcoded values
- Use `match` over long `if/elif` chains
- Every `_process(delta)` must multiply by delta
- Avoid `get_node()` — use `@onready` or `%UniqueName` annotations
- Document public API with GDScript doc comments (`##`)
