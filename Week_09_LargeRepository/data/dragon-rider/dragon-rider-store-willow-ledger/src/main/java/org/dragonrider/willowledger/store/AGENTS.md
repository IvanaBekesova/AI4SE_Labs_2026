# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `AuditLedger.java: AuditLedger`
- `CustodyLedger.java: CustodyLedger`
- `package-info.java`
- `TreasuryLedger.java: TreasuryLedger`
- Direct public/protected methods include: createSchema, saveEvent, getEventByUUID, getFeatureUsageHitCount, getHostHitCount, getUserHitCount, getSourceHitCount, getFeatureUsageHistory, searchFeatureUsageEvents, getAuditTrail.

## Connections
- This folder belongs under `dragon-rider-store-willow-ledger/src/main/java/org/dragonrider/willowledger`.
- Direct child folders: `dto/`, `rowmapper/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.EventSeries`, `org.dragonrider.audit.MutableHitCount`, `org.dragonrider.audit.chart`, `org.dragonrider.audit.repository`, `org.dragonrider.core.Feature`.
- External imports visible in direct Java files include `java.sql.DatabaseMetaData`, `java.sql.ResultSet`, `java.sql.SQLException`, `java.sql.Timestamp`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Iterator`, `java.util.LinkedHashMap`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
