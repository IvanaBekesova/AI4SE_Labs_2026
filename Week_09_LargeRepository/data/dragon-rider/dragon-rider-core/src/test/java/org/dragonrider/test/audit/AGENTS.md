# audit

## Purpose
Audit-event models, publishing, repositories, chart helpers, and proxies.

## Key contents
- `AbstractEventRepositoryTest.java: AbstractEventRepositoryTest`
- `AuditBeanTest.java: AuditBeanTest`
- `EventWorkerTest.java: EventWorkerTest`
- `InMemoryEventRepositoryTest.java: InMemoryEventRepositoryTest`
- `PropertyStoreAuditProxyTest.java: PropertyStoreAuditProxyTest`
- `RelicVaultAuditProxyTest.java: RelicVaultAuditProxyTest`
- `SettlementLedgerSchemaTest.java: SettlementLedgerSchemaTest`
- `SettlementLedgerTest.java: SettlementLedgerTest`
- `SettlementLedgerWithSchema.java: SettlementLedgerWithSchema`
- Direct public/protected methods include: setUp, generateFeatureUsageEvent, generateRandomFeatureUsageEvent, populateRepository, testSaveEventUnit, testSaveEventNull, testSaveAuditTrail, testPieChart, testFeatureUsageBarCharts, testFeatureUsageHitCount.

## Connections
- This folder belongs under `dragon-rider-core/src/test/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventBuilder`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventPublisher`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.EventRejectedExecutionHandler`, `org.dragonrider.audit.EventSeries`.
- External imports visible in direct Java files include `java.sql.SQLException`, `java.text.SimpleDateFormat`, `java.util.ArrayList`, `java.util.HashMap`, `java.util.Map`, `java.util.concurrent`, `javax.sql.DataSource`, `org.junit.After`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
