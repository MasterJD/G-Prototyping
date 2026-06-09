---
name: testing
description: Testing framework and conventions for Godot 4 GDScript testing.
---

# Testing Standards

## Framework

This project uses Godot 4's built-in testing with GDScript 2.0. Tests live in `tests/` and mirror the `scenes/` and `scripts/` structure.

## Test Structure

```
tests/
├── unit/             # Unit tests for scripts
├── integration/      # Integration tests for systems
└── scenes/           # Test scenes for visual/input testing
```

## Conventions

- Test script naming: `test_<script_name>.gd`
- Each test file tests one class or system
- Use `assert()` and `assert_eq()` from the testing API

## Naming

- Test methods: `test_<what_is_being_tested>()`
- Test scenes: `test_<feature>.tscn`

## Coverage

- All public methods should have at least one test
- Signal emission and connection should be tested
- Edge cases: empty input, null values, boundary conditions
