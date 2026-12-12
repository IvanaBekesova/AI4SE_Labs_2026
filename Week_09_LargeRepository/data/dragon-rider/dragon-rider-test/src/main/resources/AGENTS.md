# resources

## Purpose
Module resources, configuration, metadata, or static/test data consumed by the module.

## Key contents
- `logback-test.xml`, `logback.xml`, `test-dragon-rider-features.xml`

## Connections
- This folder belongs under `dragon-rider-test/src/main`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Keep resources on the classpath and reference them by relative/resource name rather than repository paths.
