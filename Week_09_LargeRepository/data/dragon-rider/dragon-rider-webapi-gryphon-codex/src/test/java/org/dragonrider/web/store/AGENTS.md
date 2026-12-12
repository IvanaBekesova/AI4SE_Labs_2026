# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `RelicVaultHttpTest.java: RelicVaultHttpTest`
- `RelicVaultHttpTestIT.java: RelicVaultHttpTestIT`
- Direct public/protected methods include: initializingInMemory, initStore, testGrantRoleToFeatureRoleDoesNotExist, testStoreHasBeenInitialized, testUpdateFlipLessAutorisation, shutDownInMemeoryServer.

## Connections
- This folder belongs under `dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.test.TestsDragonRiderConstants`, `org.dragonrider.test.store`, `org.dragonrider.web.api`, `org.dragonrider.web.jersey2`.
- External imports visible in direct Java files include `org.glassfish.jersey`, `org.junit.AfterClass`, `org.junit.Assert`, `org.junit.BeforeClass`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
