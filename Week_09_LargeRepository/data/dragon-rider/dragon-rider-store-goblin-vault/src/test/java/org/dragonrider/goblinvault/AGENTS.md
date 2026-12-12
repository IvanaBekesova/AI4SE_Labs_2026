# goblinvault

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `EventRepositoryGoblinVaultTest.java: EventRepositoryGoblinVaultTest`
- `PropertyStoreGoblinVaultTest.java: PropertyStoreGoblinVaultTest`
- `RelicVaultGoblinVaultTest.java: RelicVaultGoblinVaultTest`
- Direct public/protected methods include: initRepository, initPropertyStore, testCreateSchema, initStore.

## Connections
- This folder belongs under `dragon-rider-store-goblin-vault/src/test/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.repository`, `org.dragonrider.core.RelicVault`, `org.dragonrider.goblinvault.store`, `org.dragonrider.property.store`, `org.dragonrider.test.audit`, `org.dragonrider.test.propertystore`, `org.dragonrider.test.store`.
- External imports visible in direct Java files include `org.junit.Ignore`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
