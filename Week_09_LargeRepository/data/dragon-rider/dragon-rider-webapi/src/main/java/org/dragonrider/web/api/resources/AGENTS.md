# resources

## Purpose
Module resources, configuration, metadata, or static/test data consumed by the module.

## Key contents
- `AbstractResource.java: AbstractResource`
- `DragonRiderResource.java: DragonRiderResource`
- `FeatureResource.java: FeatureResource`
- `GroupResource.java: GroupResource`
- `MonitoringResource.java: MonitoringResource`
- `package-info.java`
- `PropertyResource.java: PropertyResource`
- `PropertyStoreResource.java: PropertyStoreResource`
- `RelicVaultResource.java: RelicVaultResource`
- `RuntimeExceptionMapper.java: RuntimeExceptionMapper`
- Direct public/protected methods include: getRepo, getRelicVault, getPropertyStore, setPropertyStore, getStatus, getSecurityStatus, check, checkPOST, read, upsertFeature.

## Connections
- This folder belongs under `dragon-rider-webapi/src/main/java/org/dragonrider/web/api`.
- Direct child folders: `domain/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.repository`, `org.dragonrider.cache.DragonRiderCacheProxy`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.core.ToggleContext`, `org.dragonrider.exception.FeatureAccessException`, `org.dragonrider.exception.FeatureAlreadyExistException`.
- External imports visible in direct Java files include `com.fasterxml.jackson`, `io.swagger.annotations`, `java.net.URI`, `java.net.URISyntaxException`, `java.util.ArrayList`, `java.util.Calendar`, `java.util.Date`, `java.util.HashMap`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Keep resources on the classpath and reference them by relative/resource name rather than repository paths.
