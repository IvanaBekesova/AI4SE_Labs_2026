# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `package-info.java`
- `PropertyStoreCouncilSeal.java: PropertyStoreCouncilSeal`
- `RelicVaultCouncilSeal.java: RelicVaultCouncilSeal`

## Connections
- This folder belongs under `dragon-rider-store-council-seal/src/main/java/org/dragonrider/councilseal`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.RelicVault`, `org.dragonrider.councilseal.CouncilSealConnection`, `org.dragonrider.property.store`, `org.dragonrider.store.kv`, `org.dragonrider.utils.mapping`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
