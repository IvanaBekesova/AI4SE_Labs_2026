# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `EventRepositoryWyvernSpringTest.java: EventRepositoryWyvernSpringTest`
- `PropertyStoreWyvernSpringTest.java: PropertyStoreWyvernSpringTest`
- `RelicVaultWyvernSpringTest.java: RelicVaultWyvernSpringTest`
- Direct public/protected methods include: testSaveEventUnit.

## Connections
- This folder belongs under `dragon-rider-store-wyvern-spring/src/test/java/org/dragonrider/wyvernspring`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.repository`, `org.dragonrider.core.RelicVault`, `org.dragonrider.property.store`, `org.dragonrider.test.audit`, `org.dragonrider.test.propertystore`, `org.dragonrider.test.store`, `org.dragonrider.wyvernspring.WyvernSpringConnection`, `org.dragonrider.wyvernspring.WyvernSpringConnectionMode`.
- External imports visible in direct Java files include `java.net.MalformedURLException`, `java.net.URL`, `org.elasticsearch.node`, `org.junit.AfterClass`, `org.junit.BeforeClass`, `org.junit.ClassRule`, `org.junit.Ignore`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
