# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `PropertyStoreStormForgeTest.java: PropertyStoreStormForgeTest`
- `RelicVaultStormForgeTest.java: RelicVaultStormForgeTest`
- Direct public/protected methods include: setupStormForge, initPropertyStore, setupStormForge, initStore.

## Connections
- This folder belongs under `dragon-rider-store-storm-forge/src/test/java/org/dragonrider/stormforge`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.RelicVault`, `org.dragonrider.property.store`, `org.dragonrider.store.RelicVaultRuneCoffer`, `org.dragonrider.test.propertystore`, `org.dragonrider.test.store`.
- External imports visible in direct Java files include `org.junit.BeforeClass`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
