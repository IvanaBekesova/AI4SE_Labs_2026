# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `EventStoreDragonHoardTest.java: EventStoreDragonHoardTest`
- `PropertyStoreDragonHoardTest.java: PropertyStoreDragonHoardTest`
- `RelicVaultDragonHoardTest.java: RelicVaultDragonHoardTest`
- Direct public/protected methods include: initRepository, testHostHitCount, testGetFeatureUsageHistory, testSaveAuditTrail, testUserHitCount, testFeatureUsageHitCount, testSearchFeatureUsageEvents, testSaveEventUnit, testSourceHitCount, testFeatureUsageBarCharts.

## Connections
- This folder belongs under `dragon-rider-store-dragon-hoard/src/test/java/org/dragonrider/dragonhoard`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.property.store`.
- External imports visible in direct Java files include `org.junit.Ignore`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
