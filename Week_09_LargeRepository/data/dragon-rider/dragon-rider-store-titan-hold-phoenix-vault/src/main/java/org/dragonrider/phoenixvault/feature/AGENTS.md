# feature

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `FeaturePhoenixVaultClient.java: FeaturePhoenixVaultClient`
- `FeaturePhoenixVaultMapper.java: FeaturePhoenixVaultMapper`
- `RelicVaultPhoenixVault.java: RelicVaultPhoenixVault`
- Direct public/protected methods include: notFoundException, put, get, getAll, loadProperties, createTable, toStore, fromStore, exist, create.

## Connections
- This folder belongs under `dragon-rider-store-titan-hold-phoenix-vault/src/main/java/org/dragonrider/phoenixvault`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.exception.FeatureNotFoundException`, `org.dragonrider.exception.GroupNotFoundException`, `org.dragonrider.mapper.FeatureMapper`, `org.dragonrider.phoenixvault.PhoenixVaultClient`, `org.dragonrider.phoenixvault.PhoenixVaultConstants`, `org.dragonrider.property.Property`, `org.dragonrider.store.AbstractRelicVault`.
- External imports visible in direct Java files include `com.amazonaws.services`, `com.amazonaws.util`, `java.util.*`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`, `org.slf4j.Logger`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
