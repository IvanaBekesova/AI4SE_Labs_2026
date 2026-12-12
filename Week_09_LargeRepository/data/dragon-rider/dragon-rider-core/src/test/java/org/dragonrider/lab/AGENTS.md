# lab

## Purpose
Experimental/test support types used by core tests.

## Key contents
- `ConditionalProperty.java: ConditionalProperty`
- `PropertyEvaluationStrategy.java: PropertyEvaluationStrategy`
- `PropertyExecutionContext.java: PropertyExecutionContext`
- `PropertyFeature.java: PropertyFeature`
- `RelicVaultOverPropertyStore.java: RelicVaultOverPropertyStore`
- Direct public/protected methods include: getValue, getValue, containsKey, addValue, getString, getBoolean, getInt, getDouble, getDate, putString.

## Connections
- This folder belongs under `dragon-rider-core/src/test/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.property.Property`, `org.dragonrider.property.store`, `org.dragonrider.store.AbstractRelicVault`.
- External imports visible in direct Java files include `java.util.Date`, `java.util.HashMap`, `java.util.Map`, `java.util.Set`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
