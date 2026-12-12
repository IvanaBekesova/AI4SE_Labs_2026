# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `PropertyStoreEmberForgeTest.java: PropertyStoreEmberForgeTest`
- `RelicVaultEmberForgeTest.java: RelicVaultEmberForgeTest`
- Direct public/protected methods include: startEmberForge, initPropertyStore, stopEmberForge, startEmberForge, initStore, stopEmberForge.

## Connections
- This folder belongs under `dragon-rider-store-ember-forge/src/test/java/org/dragonrider/emberforge`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.RelicVault`, `org.dragonrider.emberforge.store`, `org.dragonrider.property.store`, `org.dragonrider.store.PropertyStoreRuneCoffer`, `org.dragonrider.store.RelicVaultRuneCoffer`, `org.dragonrider.test.propertystore`, `org.dragonrider.test.store`.
- External imports visible in direct Java files include `org.apache.emberforge`, `org.junit.AfterClass`, `org.junit.BeforeClass`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
