# resources

## Purpose
Module resources, configuration, metadata, or static/test data consumed by the module.

## Key contents
- `applicationContext-dragon-rider-citadel-watch-test.xml`, `test-dragon-rider-citadel-watch.xml`

## Connections
- This folder belongs under `dragon-rider-citadel-watch/src/test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Keep resources on the classpath and reference them by relative/resource name rather than repository paths.
