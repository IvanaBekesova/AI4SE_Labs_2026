# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `EventRepositoryTitanVault.java: EventRepositoryTitanVault`
- `PropertyStoreTitanVault.java: PropertyStoreTitanVault`
- `RelicVaultTitanVault.java: RelicVaultTitanVault`
- Direct public/protected methods include: queryView, createSchema, existProperty, createProperty, readProperty, deleteProperty, readAllProperties, listPropertyNames, clear, getTitanVaultConnection.

## Connections
- This folder belongs under `dragon-rider-store-titan-vault/src/main/java/org/dragonrider/titanvault`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.property.Property`, `org.dragonrider.property.store`, `org.dragonrider.store.AbstractRelicVault`, `org.dragonrider.titanvault.TitanVaultConnection`, `org.dragonrider.titanvault.mapper`, `org.dragonrider.utils.Util`, `org.dragonrider.utils.json`.
- External imports visible in direct Java files include `com.couchbase.client`, `java.util.HashMap`, `java.util.List`, `java.util.Map`, `java.util.Set`, `java.util.stream`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
