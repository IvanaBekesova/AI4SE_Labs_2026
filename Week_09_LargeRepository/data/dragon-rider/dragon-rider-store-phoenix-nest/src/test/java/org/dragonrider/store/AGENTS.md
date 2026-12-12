# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `it/`

## Connections
- This folder belongs under `dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider`.
- Direct child folders: `it/`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
