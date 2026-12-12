# resources

## Purpose
Module resources, configuration, metadata, or static/test data consumed by the module.

## Key contents
- `springns-tags-1.4.xsd`, `META-INF/`

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/main`.
- Direct child folders: `META-INF/`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Keep resources on the classpath and reference them by relative/resource name rather than repository paths.
