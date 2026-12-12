# feature

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `RelicVaultPhoenixVaultIT.java: RelicVaultPhoenixVaultIT`
- Direct public/protected methods include: init, clean, initStore, addRoleToFeatureWithoutRole, addEmptyStringAsRole.

## Connections
- This folder belongs under `dragon-rider-store-titan-hold-phoenix-vault/src/test/java/org/dragonrider/phoenixvault`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.test.TestsDragonRiderConstants`, `org.dragonrider.test.store`.
- External imports visible in direct Java files include `cloud.localstack.docker`, `com.amazonaws.client`, `com.amazonaws.services`, `org.junit.AfterClass`, `org.junit.Assert`, `org.junit.BeforeClass`, `org.junit.Ignore`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
