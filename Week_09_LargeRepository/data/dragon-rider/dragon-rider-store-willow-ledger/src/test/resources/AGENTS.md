# resources

## Purpose
Module resources, configuration, metadata, or static/test data consumed by the module.

## Key contents
- `applicationContext-jdbc-test.xml`, `ddl-prefix-data.sql`, `ddl-prefix-schema.sql`, `ff-store.sql`, `schemanamed-ff-store.sql`

## Connections
- This folder belongs under `dragon-rider-store-willow-ledger/src/test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Keep resources on the classpath and reference them by relative/resource name rather than repository paths.
