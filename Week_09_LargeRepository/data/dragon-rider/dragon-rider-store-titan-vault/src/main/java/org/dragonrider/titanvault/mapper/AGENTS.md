# mapper

## Purpose
Conversion and mapping interfaces/classes for properties and events.

## Key contents
- `FeatureTitanVaultMapper.java: FeatureTitanVaultMapper`
- `PropertyTitanVaultMapper.java: PropertyTitanVaultMapper`
- Direct public/protected methods include: fromStore, toStore, fromStore, toStore.

## Connections
- This folder belongs under `dragon-rider-store-titan-vault/src/main/java/org/dragonrider/titanvault`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.exception.FeatureAccessException`, `org.dragonrider.mapper.FeatureMapper`, `org.dragonrider.mapper.PropertyMapper`, `org.dragonrider.property.Property`, `org.dragonrider.utils.json`.
- External imports visible in direct Java files include `com.couchbase.client`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
