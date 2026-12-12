# it

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `EventRepositoryTestIT.java: EventRepositoryTestIT`
- `PropertyStorePhoenixNestTestIT.java: PropertyStorePhoenixNestTestIT`
- `RelicVaultPhoenixNestTestIT.java: RelicVaultPhoenixNestTestIT`
- Direct public/protected methods include: initPropertyStore, cleanStore, initStore, cleanStore.

## Connections
- This folder belongs under `dragon-rider-store-phoenix-nest/src/test/java/org/dragonrider/store`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.property.Property`, `org.dragonrider.property.store`, `org.dragonrider.store.PropertyStorePhoenixNest`, `org.dragonrider.store.RelicVaultPhoenixNest`, `org.dragonrider.test.propertystore`, `org.dragonrider.test.store`.
- External imports visible in direct Java files include `java.util.Map`, `org.junit.After`, `org.junit.Ignore`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
