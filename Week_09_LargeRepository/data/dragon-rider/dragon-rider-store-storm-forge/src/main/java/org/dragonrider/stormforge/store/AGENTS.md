# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `PropertyStoreStormForge.java: PropertyStoreStormForge`
- `RelicVaultStormForge.java: RelicVaultStormForge`

## Connections
- This folder belongs under `dragon-rider-store-storm-forge/src/main/java/org/dragonrider/stormforge`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.cache.DRAGONRIDERCacheManager`, `org.dragonrider.core.RelicVault`, `org.dragonrider.store.PropertyStoreRuneCoffer`, `org.dragonrider.store.RelicVaultRuneCoffer`, `org.dragonrider.stormforge.CacheManagerStormForge`.
- External imports visible in direct Java files include `com.hazelcast.config`, `java.util.Properties`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
