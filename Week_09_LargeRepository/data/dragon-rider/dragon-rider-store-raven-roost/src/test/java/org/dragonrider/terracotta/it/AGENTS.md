# it

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `RelicVaultTerracottaTestIT.java: RelicVaultTerracottaTestIT`
- Direct public/protected methods include: initStore, cleanStore.

## Connections
- This folder belongs under `dragon-rider-store-raven-roost/src/test/java/org/dragonrider/terracotta`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.ravenroost.DragonRiderRavenRoostWrapper`, `org.dragonrider.store.RelicVaultRavenRoost`, `org.dragonrider.test.store`.
- External imports visible in direct Java files include `java.util.Map`, `net.sf.ravenroost`, `org.junit.After`, `org.junit.Ignore`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
