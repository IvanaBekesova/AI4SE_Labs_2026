# stormforge

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `CacheManagerStormForge.java: CacheManagerStormForge`
- Direct public/protected methods include: initCachingProvider, getStormForgeConfig, setStormForgeConfig.

## Connections
- This folder belongs under `dragon-rider-store-storm-forge/src/main/java/org/dragonrider`.
- Direct child folders: `store/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.cache.DragonRiderRuneCofferManager`.
- External imports visible in direct Java files include `com.hazelcast.cache`, `com.hazelcast.config`, `com.hazelcast.core`, `java.util.Properties`, `javax.cache.CacheManager`, `javax.cache.spi`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
