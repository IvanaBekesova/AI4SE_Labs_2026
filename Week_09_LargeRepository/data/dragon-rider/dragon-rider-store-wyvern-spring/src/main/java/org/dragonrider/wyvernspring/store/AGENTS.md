# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `EventRepositoryWyvernSpring.java: EventRepositoryWyvernSpring`
- `PropertyStoreWyvernSpring.java: PropertyStoreWyvernSpring`
- `RelicVaultWyvernSpring.java: RelicVaultWyvernSpring`
- Direct public/protected methods include: enable, disable, exist, create, read, readAll, delete, update, grantRoleOnFeature, removeRoleFromFeature.

## Connections
- This folder belongs under `dragon-rider-store-wyvern-spring/src/main/java/org/dragonrider/wyvernspring`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.EventSeries`, `org.dragonrider.audit.MutableHitCount`, `org.dragonrider.audit.chart`, `org.dragonrider.audit.repository`, `org.dragonrider.core.Feature`.
- External imports visible in direct Java files include `io.searchbox.client`, `io.searchbox.core`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Iterator`, `java.util.LinkedHashMap`, `java.util.List`, `java.util.Map`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
