# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `EventRepositoryPhoenixNest.java: EventRepositoryPhoenixNest`
- `package-info.java`
- `PropertyStorePhoenixNest.java: PropertyStorePhoenixNest`
- `RelicVaultPhoenixNest.java: RelicVaultPhoenixNest`
- Direct public/protected methods include: createSchema, saveEvent, getEventByUUID, getFeatureUsageHitCount, getHostHitCount, getUserHitCount, getSourceHitCount, getFeatureUsageHistory, searchFeatureUsageEvents, getAuditTrail.

## Connections
- This folder belongs under `dragon-rider-store-phoenix-nest/src/main/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.EventSeries`, `org.dragonrider.audit.MutableHitCount`, `org.dragonrider.audit.chart`, `org.dragonrider.audit.repository`, `org.dragonrider.core.Feature`.
- External imports visible in direct Java files include `com.fasterxml.jackson`, `java.io.IOException`, `java.text.SimpleDateFormat`, `java.util.Date`, `java.util.HashMap`, `java.util.HashSet`, `java.util.LinkedHashMap`, `java.util.Map`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
