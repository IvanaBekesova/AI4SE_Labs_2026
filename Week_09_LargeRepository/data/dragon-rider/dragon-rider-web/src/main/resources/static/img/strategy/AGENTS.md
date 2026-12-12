# strategy

## Purpose
Feature-flipping strategies for lists, expressions, scheduling, and request filtering.

## Key contents
- `s-oracle-brew.png`

## Connections
- This folder belongs under `dragon-rider-web/src/main/resources/static/img`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Strategy implementations are selected through the core toggle doctrine; check constructor and enable/disable semantics.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
