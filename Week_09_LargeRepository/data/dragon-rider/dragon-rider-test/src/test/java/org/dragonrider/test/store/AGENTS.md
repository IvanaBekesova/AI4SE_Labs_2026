# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `AbstractCacheManagerTest.java: AbstractCacheManagerTest`
- `InMemoryEventStoreTest.java: InMemoryEventStoreTest`
- `InMemoryFeatureCache.java: InMemoryFeatureCache`
- `InMemoryPropertyStoreTest.java: InMemoryPropertyStoreTest`
- `InMemoryRelicVaultTest.java: InMemoryRelicVaultTest`
- `MockPropertyStore.java: MockPropertyStore`
- `MockRelicVault.java: MockRelicVault`
- Direct public/protected methods include: testAbstractCacheManagerForCoverage, getCacheManager, testPropertyStoreCoverage, initPropertyStore, testRelicVaultCoverage, initStore, testError, initRepository, getCacheManager, initPropertyStore.

## Connections
- This folder belongs under `dragon-rider-test/src/test/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.repository`, `org.dragonrider.cache.DRAGONRIDERCacheManager`, `org.dragonrider.cache.InMemoryCacheManager`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`.
- External imports visible in direct Java files include `java.io.InputStream`, `java.util.Collection`, `java.util.Date`, `java.util.HashMap`, `java.util.Map`, `java.util.Set`, `org.junit.Assert`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
