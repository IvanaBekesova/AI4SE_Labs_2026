# resources

## Purpose
Module resources, configuration, metadata, or static/test data consumed by the module.

## Key contents
- `dragon-rider.xml`, `logback.xml`, `test-phoenix-nest-applicationContext.xml`

## Connections
- This folder belongs under `dragon-rider-store-phoenix-nest/src/test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Keep resources on the classpath and reference them by relative/resource name rather than repository paths.
