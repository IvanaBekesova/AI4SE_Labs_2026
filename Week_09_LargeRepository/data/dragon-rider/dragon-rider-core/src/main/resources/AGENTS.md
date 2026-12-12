# resources

## Purpose
Module resources, configuration, metadata, or static/test data consumed by the module.

## Key contents
- `dragon-rider-1.2.0.xsd`, `dragon-rider-1.3.0.xsd`, `dragon-rider-1.4.0.xsd`, `dragon-rider-1.5.xsd`, `dragon-rider-1.6.xsd`, `schema-ddl-db2.sql`, `schema-ddl.sql`, `schema-drop.sql`

## Connections
- This folder belongs under `dragon-rider-core/src/main`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Keep resources on the classpath and reference them by relative/resource name rather than repository paths.
