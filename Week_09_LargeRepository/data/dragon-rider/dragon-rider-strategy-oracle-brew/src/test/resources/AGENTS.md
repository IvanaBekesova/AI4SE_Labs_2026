# resources

## Purpose
Module resources, configuration, metadata, or static/test data consumed by the module.

## Key contents
- `dragon-rider-drl.xml`, `dragon-rider-kbase.xml`, `dragon-riderOracleBrewSample.drl`, `META-INF/`

## Connections
- This folder belongs under `dragon-rider-strategy-oracle-brew/src/test`.
- Direct child folders: `META-INF/`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Keep resources on the classpath and reference them by relative/resource name rather than repository paths.
