# json

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonRiderCustomObjectMapper.java: DragonRiderCustomObjectMapper`
- `EventJsonParser.java: EventJsonParser`
- `FeatureJsonParser.java: FeatureJsonParser`
- `package-info.java`
- `PropertyJsonParser.java: PropertyJsonParser`
- Direct public/protected methods include: parseEvent, eventArrayToJson, parseEventArray, parseFeature, parsePermissions, featureArrayToJson, parseFlipStrategyAsJson, parseFlipStrategy, parseFeatureArray, parseProperty.

## Connections
- This folder belongs under `dragon-rider-utils-json/src/main/java/org/dragonrider/utils`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.core.Feature`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.property.Property`, `org.dragonrider.property.util`, `org.dragonrider.utils.MappingUtil`.
- External imports visible in direct Java files include `com.fasterxml.jackson`, `java.io.IOException`, `java.text.SimpleDateFormat`, `java.util.*`, `java.util.ArrayList`, `java.util.HashMap`, `java.util.HashSet`, `java.util.LinkedHashMap`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
