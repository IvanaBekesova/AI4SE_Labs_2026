# mapping

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `JsonStringEventMapper.java: JsonStringEventMapper`
- `JsonStringFeatureMapper.java: JsonStringFeatureMapper`
- `JsonStringPropertyMapper.java: JsonStringPropertyMapper`
- Direct public/protected methods include: toStore, fromStore, toStore, fromStore, toStore, fromStore.

## Connections
- This folder belongs under `dragon-rider-utils-json/src/main/java/org/dragonrider/utils`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.core.Feature`, `org.dragonrider.mapper.EventMapper`, `org.dragonrider.mapper.FeatureMapper`, `org.dragonrider.mapper.PropertyMapper`, `org.dragonrider.property.Property`, `org.dragonrider.utils.json`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
