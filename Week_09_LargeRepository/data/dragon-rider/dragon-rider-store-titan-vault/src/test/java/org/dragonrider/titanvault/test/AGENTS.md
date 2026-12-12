# test

## Purpose
JUnit test support and test fixtures for this package hierarchy.

## Key contents
- `PropertyStoreTitanVaultTest.java: PropertyStoreTitanVaultTest`
- `RelicVaultTitanVaultTest.java: RelicVaultTitanVaultTest`
- Direct public/protected methods include: initPropertyStore, initStore.

## Connections
- This folder belongs under `dragon-rider-store-titan-vault/src/test/java/org/dragonrider/titanvault`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.RelicVault`, `org.dragonrider.property.store`, `org.dragonrider.test.propertystore`, `org.dragonrider.test.store`, `org.dragonrider.titanvault.TitanVaultConnection`, `org.dragonrider.titanvault.store`.
- External imports visible in direct Java files include `org.junit.Ignore`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
