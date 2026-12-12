# goblinvault

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `GoblinVaultConnection.java: GoblinVaultConnection`
- `GoblinVaultConstants.java: GoblinVaultConstants`
- Direct public/protected methods include: checkGoblinVaultConfiguration, createTable, truncateTable, listTablesName, getConfig.

## Connections
- This folder belongs under `dragon-rider-store-goblin-vault/src/main/java/org/dragonrider`.
- Direct child folders: `mapper/`, `store/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `java.io.IOException`, `java.util.Arrays`, `java.util.Set`, `java.util.stream`, `org.apache.hadoop`, `org.slf4j.Logger`, `org.slf4j.LoggerFactory`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
