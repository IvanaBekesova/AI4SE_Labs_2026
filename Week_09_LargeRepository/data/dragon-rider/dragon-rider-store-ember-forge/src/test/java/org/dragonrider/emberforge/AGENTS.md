# emberforge

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `CacheManagerEmberForgeTest.java: CacheManagerEmberForgeTest`
- Direct public/protected methods include: startEmberForge, getCacheManager, stopEmberForge.

## Connections
- This folder belongs under `dragon-rider-store-ember-forge/src/test/java/org/dragonrider`.
- Direct child folders: `store/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.cache.DRAGONRIDERCacheManager`, `org.dragonrider.test.cache`.
- External imports visible in direct Java files include `javax.cache.CacheManager`, `org.apache.emberforge`, `org.junit.AfterClass`, `org.junit.BeforeClass`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
