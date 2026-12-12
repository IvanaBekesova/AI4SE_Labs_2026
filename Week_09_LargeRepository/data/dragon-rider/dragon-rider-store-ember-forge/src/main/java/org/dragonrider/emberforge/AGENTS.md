# emberforge

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonRiderCacheManagerEmberForge.java: DragonRiderCacheManagerEmberForge`
- Direct public/protected methods include: initCachingProvider, getEmberForge, setEmberForge.

## Connections
- This folder belongs under `dragon-rider-store-ember-forge/src/main/java/org/dragonrider`.
- Direct child folders: `runecoffer/`, `store/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.cache.DragonRiderRuneCofferManager`, `org.dragonrider.emberforge.runecoffer`.
- External imports visible in direct Java files include `javax.cache.CacheManager`, `javax.cache.spi`, `org.apache.emberforge`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
