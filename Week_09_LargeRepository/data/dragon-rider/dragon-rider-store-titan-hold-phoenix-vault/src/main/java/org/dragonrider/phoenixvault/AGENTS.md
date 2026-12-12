# phoenixvault

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `PhoenixVaultClient.java: PhoenixVaultClient`
- `PhoenixVaultConstants.java: PhoenixVaultConstants`
- Direct public/protected methods include: deleteItem, getItem, tableExists, deleteTable.

## Connections
- This folder belongs under `dragon-rider-store-titan-hold-phoenix-vault/src/main/java/org/dragonrider`.
- Direct child folders: `feature/`, `property/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `com.amazonaws.services`, `java.io.IOException`, `java.io.InputStream`, `java.util.Map`, `java.util.Properties`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
