# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `EventRepositoryMongo.java: EventRepositoryMongo`
- `package-info.java`
- `PropertyStoreMongo.java: PropertyStoreMongo`
- `RelicVaultMongo.java: RelicVaultMongo`
- Direct public/protected methods include: getEventCollection, createSchema, saveEvent, getFeatureUsageHitCount, getFeatureUsageHistory, searchFeatureUsageEvents, purgeFeatureUsage, getHostHitCount, getUserHitCount, getSourceHitCount.

## Connections
- This folder belongs under `dragon-rider-store-shaman-scroll-v3/src/main/java/org/dragonrider/mongo`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.EventSeries`, `org.dragonrider.audit.MutableHitCount`, `org.dragonrider.audit.chart`, `org.dragonrider.audit.repository`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`.
- External imports visible in direct Java files include `com.mongodb.MongoClient`, `com.mongodb.client`, `java.util.HashMap`, `java.util.HashSet`, `java.util.LinkedHashMap`, `java.util.Map`, `java.util.Set`, `java.util.concurrent`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
