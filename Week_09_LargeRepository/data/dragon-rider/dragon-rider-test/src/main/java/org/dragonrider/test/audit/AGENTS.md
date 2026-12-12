# audit

## Purpose
Audit-event models, publishing, repositories, chart helpers, and proxies.

## Key contents
- `EventRepositoryTestSupport.java: EventRepositoryTestSupport`

## Connections
- This folder belongs under `dragon-rider-test/src/main/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventPublisher`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.EventSeries`, `org.dragonrider.audit.MutableHitCount`, `org.dragonrider.audit.chart`.
- External imports visible in direct Java files include `java.util.ArrayList`, `java.util.Map`, `java.util.concurrent`, `org.junit.Assert`, `org.junit.Before`, `org.junit.Test`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
