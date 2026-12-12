# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `PropertyStoreEmberForge.java: PropertyStoreEmberForge`
- `RelicVaultEmberForge.java: RelicVaultEmberForge`

## Connections
- This folder belongs under `dragon-rider-store-ember-forge/src/main/java/org/dragonrider/emberforge`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.cache.DRAGONRIDERCacheManager`, `org.dragonrider.core.RelicVault`, `org.dragonrider.emberforge.DragonRiderCacheManagerEmberForge`, `org.dragonrider.store.PropertyStoreRuneCoffer`, `org.dragonrider.store.RelicVaultRuneCoffer`.
- External imports visible in direct Java files include `org.apache.emberforge`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
