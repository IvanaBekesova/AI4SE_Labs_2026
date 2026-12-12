# kv

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `KeyValueDriver.java: KeyValueDriver`
- `KeyValueEventRepository.java: KeyValueEventRepository`
- `KeyValuePropertyStore.java: KeyValuePropertyStore`
- `KeyValueRelicVault.java: KeyValueRelicVault`
- Direct public/protected methods include: createSchema, saveEvent, getEventByUUID, getFeatureUsageHitCount, getFeatureUsageHistory, searchFeatureUsageEvents, purgeFeatureUsage, getHostHitCount, getUserHitCount, getSourceHitCount.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider/store`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.EventSeries`, `org.dragonrider.audit.MutableHitCount`, `org.dragonrider.audit.chart`, `org.dragonrider.audit.repository`, `org.dragonrider.core.Feature`.
- External imports visible in direct Java files include `java.util.HashMap`, `java.util.Map`, `java.util.Set`, `java.util.concurrent`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
