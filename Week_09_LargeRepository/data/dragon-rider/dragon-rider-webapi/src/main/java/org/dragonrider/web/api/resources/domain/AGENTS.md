# domain

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `AuthorizationsManagerApiBean.java: AuthorizationsManagerApiBean`
- `BarChartApiBean.java: BarChartApiBean`
- `BarSeriesApiBean.java: BarSeriesApiBean`
- `CacheApiBean.java: CacheApiBean`
- `DragonRiderStatusApiBean.java: DragonRiderStatusApiBean`
- `EventRepositoryApiBean.java: EventRepositoryApiBean`
- `FeatureApiBean.java: FeatureApiBean`
- `FeatureMonitoringApiBean.java: FeatureMonitoringApiBean`
- `GroupApiBean.java: GroupApiBean`
- `GroupDescApiBean.java: GroupDescApiBean`
- `package-info.java`
- `PieChartApiBean.java: PieChartApiBean`
- Direct public/protected methods include: getType, setType, getPermissions, setPermissions, getTitle, setTitle, getSeries, setSeries, getLabel, setLabel.

## Connections
- This folder belongs under `dragon-rider-webapi/src/main/java/org/dragonrider/web/api/resources`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.chart`, `org.dragonrider.audit.repository`, `org.dragonrider.cache.DragonRiderCacheProxy`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.core.ToggleDoctrine`.
- External imports visible in direct Java files include `com.fasterxml.jackson`, `io.swagger.annotations`, `java.util.ArrayList`, `java.util.HashMap`, `java.util.HashSet`, `java.util.List`, `java.util.Map`, `java.util.Set`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
