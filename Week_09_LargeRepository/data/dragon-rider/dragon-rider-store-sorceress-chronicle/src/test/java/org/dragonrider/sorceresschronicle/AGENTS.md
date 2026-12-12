# sorceresschronicle

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `EventRepositorySorceressChronicleTest.java: EventRepositorySorceressChronicleTest`
- `PropertyStoreSorceressChronicleTest.java: PropertyStoreSorceressChronicleTest`
- `RelicVaultSorceressChronicleTest.java: RelicVaultSorceressChronicleTest`
- `SorceressChronicleTest.java: SorceressChronicleTest`
- Direct public/protected methods include: startEmbeddedSorceressChronicle, initRepository, testCustom, startEmbeddedSorceressChronicle, initPropertyStore, testCustoms, startEmbeddedSorceressChronicle, initStore, testCustoms, startEmbeddedSorceressChronicle.

## Connections
- This folder belongs under `dragon-rider-store-sorceress-chronicle/src/test/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.repository`, `org.dragonrider.core.RelicVault`, `org.dragonrider.property.store`, `org.dragonrider.sorceresschronicle.store`, `org.dragonrider.test.audit`, `org.dragonrider.test.propertystore`.
- External imports visible in direct Java files include `com.datastax.driver`, `java.lang.reflect`, `org.cassandraunit.utils`, `org.junit.Assert`, `org.junit.BeforeClass`, `org.junit.Ignore`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
