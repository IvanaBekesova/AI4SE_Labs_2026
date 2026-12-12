# mapper

## Purpose
Conversion and mapping interfaces/classes for properties and events.

## Key contents
- `EventMapper.java: EventMapper`
- `FeatureMapper.java: FeatureMapper`
- `Mapper.java: Mapper`
- `package-info.java`
- `PropertyMapper.java: PropertyMapper`

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.core.Feature`, `org.dragonrider.property.Property`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
