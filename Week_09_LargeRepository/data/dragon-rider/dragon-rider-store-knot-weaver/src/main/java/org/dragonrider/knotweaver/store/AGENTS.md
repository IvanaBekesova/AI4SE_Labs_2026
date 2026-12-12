# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `package-info.java`
- `PropertyStoreKnotWeaver.java: PropertyStoreKnotWeaver`
- `RelicVaultKnotWeaver.java: RelicVaultKnotWeaver`
- Direct public/protected methods include: existProperty, createProperty, readProperty, updateProperty, deleteProperty, readAllProperties, listPropertyNames, clear, getGraphDb, setGraphDb.

## Connections
- This folder belongs under `dragon-rider-store-knot-weaver/src/main/java/org/dragonrider/knotweaver`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.exception.FeatureAlreadyExistException`, `org.dragonrider.exception.FeatureNotFoundException`, `org.dragonrider.exception.PropertyAlreadyExistException`, `org.dragonrider.knotweaver.DragonRiderKnotWeaverConstants`, `org.dragonrider.knotweaver.DragonRiderKnotWeaverLabels`, `org.dragonrider.knotweaver.DragonRiderKnotWeaverRelationShips`.
- External imports visible in direct Java files include `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`, `org.neo4j.graphdb`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
