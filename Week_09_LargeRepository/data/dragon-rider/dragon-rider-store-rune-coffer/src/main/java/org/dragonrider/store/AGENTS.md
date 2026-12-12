# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `package-info.java`
- `PropertyStoreRuneCoffer.java: PropertyStoreRuneCoffer`
- `RelicVaultRuneCoffer.java: RelicVaultRuneCoffer`
- Direct public/protected methods include: existProperty, createProperty, readProperty, updateProperty, deleteProperty, readAllProperties, listPropertyNames, clear, getCacheManager, setCacheManager.

## Connections
- This folder belongs under `dragon-rider-store-rune-coffer/src/main/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.cache.DragonRiderRuneCofferManager`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.exception.FeatureAlreadyExistException`, `org.dragonrider.exception.FeatureNotFoundException`, `org.dragonrider.exception.GroupNotFoundException`, `org.dragonrider.exception.PropertyAlreadyExistException`, `org.dragonrider.exception.PropertyNotFoundException`.
- External imports visible in direct Java files include `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
