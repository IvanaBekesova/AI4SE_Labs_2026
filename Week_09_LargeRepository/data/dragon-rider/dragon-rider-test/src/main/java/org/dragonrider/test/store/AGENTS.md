# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `package-info.java`
- `RelicVaultTestSupport.java: RelicVaultTestSupport`

## Connections
- This folder belongs under `dragon-rider-test/src/main/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.exception.FeatureAlreadyExistException`, `org.dragonrider.exception.FeatureNotFoundException`, `org.dragonrider.exception.GroupNotFoundException`, `org.dragonrider.property.EstateScroll`.
- External imports visible in direct Java files include `java.util.*`, `org.junit.Assert`, `org.junit.Before`, `org.junit.Test`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
