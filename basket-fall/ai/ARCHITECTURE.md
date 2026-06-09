# Architecture Guidelines

## 1. Scene Structure

### Root Conventions
- Main scenes use `main_` prefix (e.g., `main_menu.tscn`, `main_game.tscn`)
- Each scene should be self-contained with minimal external dependencies
- Prefer composition over inheritance: use child scenes and `add_child()` over deep inheritance trees

### Node Organization
```
root (Node/Node2D/Node3D)
├── Systems/       # Manager/controller nodes
├── UI/            # CanvasLayer with Control nodes
├── World/         # World environment, lighting
└── Entities/      # Dynamic game entities
```

## 2. Script Architecture

### Autoloads (Singletons)
- Use sparingly — prefer dependency injection via `@export`
- Naming: PascalCase, descriptive (e.g., `Logger`, `StateManager`, `EventBus`)
- Store in `scripts/autoloads/`

### Script Per Scene
- One primary script per scene, attached to the root node
- Utility scripts and shared components go in `scripts/lib/` or `scripts/components/`

### Signal-Based Communication
- Prefer signals over direct node references for decoupling
- Define signals in the script that emits them
- Connect signals in `_ready()` or via the editor

## 3. Resource System
- Define shared data as `.tres` resources
- Resources are preferred over hardcoded dictionaries for config data
- Store custom resource types in `scripts/resources/`

## 4. State Management
- Finite state machines for entities
- Global state managed through autoloads with signals for state changes
- Avoid `global` variables on autoloads — use getter/setter methods

## 5. Error Handling
- Use `@warning_ignore` sparingly and only with a comment
- Assert preconditions with `assert()` in development
- Log errors through a centralized Logger autoload
