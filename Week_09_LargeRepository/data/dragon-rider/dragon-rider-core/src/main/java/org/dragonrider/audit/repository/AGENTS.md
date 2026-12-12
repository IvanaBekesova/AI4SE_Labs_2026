# repository

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `AbstractEventRepository.java: AbstractEventRepository`
- `EventRepository.java: EventRepository`
- `InMemoryEventRepository.java: InMemoryEventRepository`
- `package-info.java`
- `SettlementLedger.java: SettlementLedger`
- Direct public/protected methods include: getFeatureUsagePieChart, getHostPieChart, getSourcePieChart, getUserPieChart, renderPieChartGradient, renderPieChartRainBow, renderBarChartRainbow, renderBarChartGradient, getTitle, orderBarDecrecent.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider/audit`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.EventSeries`, `org.dragonrider.audit.MutableHitCount`, `org.dragonrider.audit.chart`, `org.dragonrider.exception.AuditAccessException`, `org.dragonrider.exception.FeatureAccessException`.
- External imports visible in direct Java files include `java.sql.Connection`, `java.sql.PreparedStatement`, `java.sql.ResultSet`, `java.sql.SQLException`, `java.sql.Timestamp`, `java.text.SimpleDateFormat`, `java.util.Collections`, `java.util.Comparator`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
