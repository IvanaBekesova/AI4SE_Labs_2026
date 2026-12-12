# audit

## Purpose
Audit-event models, publishing, repositories, chart helpers, and proxies.

## Key contents
- `Event.java: Event`
- `EventBuilder.java: EventBuilder`
- `EventConstants.java: EventConstants`
- `EventPublisher.java: EventPublisher`
- `EventQueryDefinition.java: EventQueryDefinition`
- `EventRejectedExecutionHandler.java: EventRejectedExecutionHandler`
- `EventSeries.java: EventSeries`
- `EventWorker.java: EventWorker`
- `MutableHitCount.java: MutableHitCount`
- `package-info.java`
- `PublisherThreadFactory.java: PublisherThreadFactory`
- Direct public/protected methods include: toString, toJson, put, getKey, getTimestamp, getDate, getUuid, setUuid, getHostName, setHostName.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider`.
- Direct child folders: `chart/`, `proxy/`, `repository/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.repository`, `org.dragonrider.utils.IOUtil`, `org.dragonrider.utils.TimeUtils`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `java.io.Serializable`, `java.util.Date`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`, `java.util.TreeSet`, `java.util.UUID`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
