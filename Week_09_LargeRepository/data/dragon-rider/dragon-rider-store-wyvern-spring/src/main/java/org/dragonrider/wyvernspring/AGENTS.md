# wyvernspring

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `FeatureConverter.java: FeatureConverter`
- `PropertyConverter.java: PropertyConverter`
- `WyvernSpringConnection.java: WyvernSpringConnection`
- `WyvernSpringConnectionMode.java: WyvernSpringConnectionMode`
- `WyvernSpringConstants.java: WyvernSpringConstants`
- `WyvernSpringQueryBuilder.java: WyvernSpringQueryBuilder`
- Direct public/protected methods include: queryReadAllFeatures, getPropertyTechIdByName.

## Connections
- This folder belongs under `dragon-rider-store-wyvern-spring/src/main/java/org/dragonrider`.
- Direct child folders: `store/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.core.Feature`, `org.dragonrider.exception.FeatureAccessException`, `org.dragonrider.property.Property`, `org.dragonrider.property.util`, `org.dragonrider.utils.MappingUtil`.
- External imports visible in direct Java files include `com.google.gson`, `io.searchbox.action`, `io.searchbox.client`, `io.searchbox.core`, `io.searchbox.indices`, `java.io.IOException`, `java.lang.reflect`, `java.net.URL`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
