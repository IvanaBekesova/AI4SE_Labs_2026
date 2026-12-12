# resources

## Purpose
Module resources, configuration, metadata, or static/test data consumed by the module.

## Key contents
- `applicationContext.xml`, `ddl-prefix-data.sql`, `ddl-prefix-schema.sql`, `dragon-rider-parser-all.xml`, `dragon-rider-parser-features.xml`, `dragon-rider-parser-properties.xml`, `dragon-rider.xml`, `ff-invalidstore.sql`, `ff-store.sql`, `logback.xml`

## Connections
- This folder belongs under `dragon-rider-core/src/test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Keep resources on the classpath and reference them by relative/resource name rather than repository paths.
