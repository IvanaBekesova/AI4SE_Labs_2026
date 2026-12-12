# controller

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `AbstractController.java: AbstractController`
- `AdminConsoleController.java: AdminConsoleController`
- `AuditController.java: AuditController`
- `FeaturesController.java: FeaturesController`
- `FeatureUsageController.java: FeatureUsageController`
- `HomeController.java: HomeController`
- `InfosController.java: InfosController`
- `NotFoundController.java: NotFoundController`
- `OperationsController.java: OperationsController`
- `PropertiesController.java: PropertiesController`
- `SettingsController.java: SettingsController`
- `StaticResourceController.java: StaticResourceController`
- Direct public/protected methods include: get, post, parseQuery, buildQuery, get, post, get, post, get, post.

## Connections
- This folder belongs under `dragon-rider-web/src/main/java/org/dragonrider/web`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.chart`, `org.dragonrider.cache.DragonRiderCacheProxy`, `org.dragonrider.core.Feature`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.property.Property`.
- External imports visible in direct Java files include `java.io.FileNotFoundException`, `java.io.IOException`, `java.text.ParseException`, `java.text.SimpleDateFormat`, `java.util.ArrayList`, `java.util.Arrays`, `java.util.Calendar`, `java.util.Collections`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
