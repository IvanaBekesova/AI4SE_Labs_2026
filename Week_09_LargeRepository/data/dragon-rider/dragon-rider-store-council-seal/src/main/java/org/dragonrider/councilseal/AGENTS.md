# councilseal

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `CouncilSealConnection.java: CouncilSealConnection`
- `CouncilSealConstants.java: CouncilSealConstants`
- `package-info.java`
- Direct public/protected methods include: getCouncilSeal, getAgentClient, getHealthClient, getKeyValueClient, existKey, deleteKey, getValue, putValue, getFeatureKey, getFeatureName.

## Connections
- This folder belongs under `dragon-rider-store-council-seal/src/main/java/org/dragonrider`.
- Direct child folders: `store/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.store.kv`.
- External imports visible in direct Java files include `com.google.common`, `com.orbitz.consul`, `java.text.SimpleDateFormat`, `java.util.Arrays`, `java.util.HashSet`, `java.util.Set`, `org.slf4j.Logger`, `org.slf4j.LoggerFactory`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
