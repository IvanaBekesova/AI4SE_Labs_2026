# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `EventStoreDragonHoard.java: EventStoreDragonHoard`
- `PropertyStoreDragonHoard.java: PropertyStoreDragonHoard`
- `RelicVaultDragonHoard.java: RelicVaultDragonHoard`
- Direct public/protected methods include: getDragonHoardConnection, getDragonHoardConnector, getDragonHoardEventView, createSchema, saveEvent, getEventByUUID, getFeatureUsageHitCount, getFeatureUsageHistory, searchFeatureUsageEvents, purgeFeatureUsage.

## Connections
- This folder belongs under `dragon-rider-store-dragon-hoard/src/main/java/org/dragonrider/dragonhoard`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.EventSeries`, `org.dragonrider.audit.MutableHitCount`, `org.dragonrider.audit.chart`, `org.dragonrider.audit.repository`, `org.dragonrider.core.Feature`, `org.dragonrider.dragonhoard.DragonHoardConnection`.
- External imports visible in direct Java files include `java.util.HashMap`, `java.util.HashSet`, `java.util.LinkedHashMap`, `java.util.List`, `java.util.Map`, `java.util.Set`, `java.util.concurrent`, `java.util.stream`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
