# property

## Purpose
Property value types, typed bean types, and property collections.

## Key contents
- `PropertyPhoenixVaultClient.java: PropertyPhoenixVaultClient`
- `PropertyPhoenixVaultMapper.java: PropertyPhoenixVaultMapper`
- `PropertyStorePhoenixVault.java: PropertyStorePhoenixVault`
- Direct public/protected methods include: notFoundException, put, get, getAll, loadProperties, createTable, toStore, fromStore, existProperty, createProperty.

## Connections
- This folder belongs under `dragon-rider-store-titan-hold-phoenix-vault/src/main/java/org/dragonrider/phoenixvault`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.exception.PropertyAlreadyExistException`, `org.dragonrider.exception.PropertyNotFoundException`, `org.dragonrider.mapper.PropertyMapper`, `org.dragonrider.phoenixvault.PhoenixVaultClient`, `org.dragonrider.phoenixvault.PhoenixVaultConstants`, `org.dragonrider.property.Property`, `org.dragonrider.property.store`, `org.dragonrider.property.util`.
- External imports visible in direct Java files include `com.amazonaws.services`, `com.amazonaws.util`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Properties`, `java.util.Set`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
