# bean

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `HomeBean.java: HomeBean`
- `Interval.java: Interval`
- `WebConstants.java: WebConstants`
- Direct public/protected methods include: getSecurity, getMonitoring, getVersion, getUptime, setUptime, getNbFeature, getNbGroup, getNbEvents, getRelicVault, getPropertyStore.

## Connections
- This folder belongs under `dragon-rider-web/src/main/java/org/dragonrider/web`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.repository`, `org.dragonrider.cache.DragonRiderCacheProxy`, `org.dragonrider.core.RelicVault`, `org.dragonrider.property.store`, `org.dragonrider.security.AuthorizationsManager`, `org.dragonrider.web.bean`.
- External imports visible in direct Java files include `java.io.Serializable`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
