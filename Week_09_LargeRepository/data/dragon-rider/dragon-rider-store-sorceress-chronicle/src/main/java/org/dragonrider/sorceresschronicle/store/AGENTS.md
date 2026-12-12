# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `EventRepositorySorceressChronicle.java: EventRepositorySorceressChronicle`
- `PropertyStoreSorceressChronicle.java: PropertyStoreSorceressChronicle`
- `RelicVaultSorceressChronicle.java: RelicVaultSorceressChronicle`
- Direct public/protected methods include: createSchema, saveEvent, getEventByUUID, getFeatureUsageHitCount, getUserHitCount, getHostHitCount, getSourceHitCount, getAuditTrail, purgeFeatureUsage, purgeAuditTrail.

## Connections
- This folder belongs under `dragon-rider-store-sorceress-chronicle/src/main/java/org/dragonrider/sorceresschronicle`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.EventSeries`, `org.dragonrider.audit.MutableHitCount`, `org.dragonrider.audit.chart`, `org.dragonrider.audit.repository`, `org.dragonrider.core.Feature`.
- External imports visible in direct Java files include `com.datastax.driver`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Iterator`, `java.util.Map`, `java.util.Set`, `java.util.concurrent`, `org.slf4j.Logger`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
