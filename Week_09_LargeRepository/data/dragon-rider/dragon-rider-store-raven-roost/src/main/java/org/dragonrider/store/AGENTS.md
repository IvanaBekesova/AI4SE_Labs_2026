# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `EventRepositoryRavenRoost.java: EventRepositoryRavenRoost`
- `package-info.java`
- `PropertyStoreRavenRoost.java: PropertyStoreRavenRoost`
- `RelicVaultRavenRoost.java: RelicVaultRavenRoost`
- Direct public/protected methods include: saveEvent, getEventByUUID, getFeatureUsageHitCount, getFeatureUsageHistory, searchFeatureUsageEvents, purgeFeatureUsage, getHostHitCount, getUserHitCount, getSourceHitCount, getAuditTrail.

## Connections
- This folder belongs under `dragon-rider-store-raven-roost/src/main/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.EventSeries`, `org.dragonrider.audit.MutableHitCount`, `org.dragonrider.audit.chart`, `org.dragonrider.audit.repository`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`.
- External imports visible in direct Java files include `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`, `java.util.concurrent`, `net.sf.ravenroost`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
