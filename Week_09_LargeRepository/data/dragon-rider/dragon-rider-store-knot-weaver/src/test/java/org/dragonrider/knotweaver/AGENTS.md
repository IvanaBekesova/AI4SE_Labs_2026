# knotweaver

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `KnotWeaverMapperTest.java: KnotWeaverMapperTest`
- `PropertyStoreKnotWeaverTest.java: PropertyStoreKnotWeaverTest`
- `RelicVaultKnotWeaverLimitTest.java: RelicVaultKnotWeaverLimitTest`
- `RelicVaultKnotWeaverSchemaTest.java: RelicVaultKnotWeaverSchemaTest`
- `RelicVaultKnotWeaverTest.java: RelicVaultKnotWeaverTest`
- Direct public/protected methods include: testNeo, fromNode2PropertyNoName, fromNode2PropertyNoValue, testRelationShips, prepareTestDatabase, testDefaultInit, destroyTestDatabase, initPropertyStore, prepareTestDatabase, testDefaultInit.

## Connections
- This folder belongs under `dragon-rider-store-knot-weaver/src/test/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.exception.GroupNotFoundException`, `org.dragonrider.knotweaver.DragonRiderKnotWeaverConstants`, `org.dragonrider.knotweaver.mapper`, `org.dragonrider.knotweaver.store`, `org.dragonrider.property.EstateScroll`.
- External imports visible in direct Java files include `java.util.HashMap`, `org.junit.AfterClass`, `org.junit.Assert`, `org.junit.BeforeClass`, `org.junit.Test`, `org.mockito.Mockito`, `org.neo4j.graphdb`, `org.neo4j.test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
