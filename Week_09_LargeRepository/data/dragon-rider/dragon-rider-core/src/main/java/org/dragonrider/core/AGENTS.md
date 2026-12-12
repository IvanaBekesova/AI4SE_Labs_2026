# core

## Purpose
Core feature-toggle domain types: features, vault access, toggle context, and doctrine.

## Key contents
- `Feature.java: Feature`
- `package-info.java`
- `RelicVault.java: RelicVault`
- `ToggleContext.java: ToggleContext`
- `ToggleDoctrine.java: ToggleDoctrine`
- Direct public/protected methods include: toString, toJson, fromJson, enable, disable, toggle, getUid, setUid, isEnable, setEnable.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.exception.PropertyNotFoundException`, `org.dragonrider.property.Property`, `org.dragonrider.property.util`, `org.dragonrider.utils.JsonUtils`, `org.dragonrider.utils.MappingUtil`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `java.io.Serializable`, `java.util.Collection`, `java.util.Date`, `java.util.HashMap`, `java.util.HashSet`, `java.util.LinkedHashMap`, `java.util.Map`, `java.util.Objects`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
