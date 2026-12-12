# runecoffer

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `EmberForgeCachingManagerImpl.java: EmberForgeCachingManagerImpl`
- `EmberForgeCachingProviderImpl.java: EmberForgeCachingProviderImpl`
- Direct public/protected methods include: getCachingProvider, getURI, getClassLoader, getProperties, createCache, getCache, getCacheNames, destroyCache, enableManagement, enableStatistics.

## Connections
- This folder belongs under `dragon-rider-store-ember-forge/src/main/java/org/dragonrider/emberforge`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.cache.DragonRiderRuneCofferManager`.
- External imports visible in direct Java files include `java.net.URI`, `java.net.URISyntaxException`, `java.util.Arrays`, `java.util.Properties`, `javax.cache.Cache`, `javax.cache.CacheManager`, `javax.cache.configuration`, `javax.cache.spi`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
