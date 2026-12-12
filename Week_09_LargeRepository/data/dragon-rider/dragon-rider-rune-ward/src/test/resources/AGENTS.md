# resources

## Purpose
Module resources, configuration, metadata, or static/test data consumed by the module.

## Key contents
- `applicationContext-dragon-rider-placeholder.xml`, `applicationContext-dragon-rider-rune-ward-test.xml`, `applicationContext-no-annotation.xml`, `dragon-rider-test.xml`, `springctx-dragonridertags-1.xml`, `springctx-dragonridertags-2.xml`, `springctx-dragonridertags-3.xml`

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Keep resources on the classpath and reference them by relative/resource name rather than repository paths.
