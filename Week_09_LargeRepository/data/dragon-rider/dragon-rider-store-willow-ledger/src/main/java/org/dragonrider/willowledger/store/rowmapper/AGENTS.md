# rowmapper

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `CustomPropertyRowMapper.java: CustomPropertyRowMapper`
- `EventRowMapper.java: EventRowMapper`
- `FeatureRowMapper.java: FeatureRowMapper`
- `HitCountRowMapper.java: HitCountRowMapper`
- `package-info.java`
- `RoleRowMapper.java: RoleRowMapper`
- Direct public/protected methods include: mapRow, mapRow, mapRow, mapRow, mapRow, getRoles.

## Connections
- This folder belongs under `dragon-rider-store-willow-ledger/src/main/java/org/dragonrider/willowledger/store`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.MutableHitCount`, `org.dragonrider.core.Feature`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`, `org.dragonrider.property.store`, `org.dragonrider.store.JdbcEventMapper`.
- External imports visible in direct Java files include `java.sql.ResultSet`, `java.sql.SQLException`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`, `org.springframework.jdbc`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
