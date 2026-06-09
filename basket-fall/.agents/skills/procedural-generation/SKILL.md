---
name: procedural-generation
description: Standards and patterns for procedural content generation in Godot 4.
---

# Procedural Generation Standards

## Principles

- Deterministic by default (seeded RNG) for reproducibility
- Generation is data-driven: parameters come from Resource files
- Generation code is separate from gameplay code
- Results can be serialized and inspected

## Architecture

```
scripts/
└── procedural/
    ├── generators/       # Generator scripts
    ├── modifiers/        # Post-processing modifiers
    ├── resources/        # Generator config resources
    └── utils/            # Shared math/noise utilities
```

## Seed Management

- Every generator accepts a seed parameter
- Default seed: `0` for testing, `null` for random
- Seeds are stored with generated output for reproduction

## Performance

- Heavy generation runs in a separate thread (`WorkerThreadPool`)
- Generated output is cached when possible
- Generation progress reported via signals
