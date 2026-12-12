# mapper

## Purpose
Conversion and mapping interfaces/classes for properties and events.

## Key contents
- `KnotWeaverMapper.java: KnotWeaverMapper`
- `package-info.java`
- Direct public/protected methods include: fromNode2Feature.

## Connections
- This folder belongs under `dragon-rider-store-knot-weaver/src/main/java/org/dragonrider/knotweaver`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.knotweaver.DragonRiderKnotWeaverConstants`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`, `org.dragonrider.property.util`, `org.dragonrider.utils.MappingUtil`.
- External imports visible in direct Java files include `java.util.Arrays`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`, `org.neo4j.graphdb`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
