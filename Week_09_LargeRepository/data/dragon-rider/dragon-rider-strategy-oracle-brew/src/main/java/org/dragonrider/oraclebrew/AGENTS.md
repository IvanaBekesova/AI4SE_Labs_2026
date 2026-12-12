# oraclebrew

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonRiderOracleBrewRequest.java: DragonRiderOracleBrewRequest`
- `DragonRiderOracleBrewService.java: DragonRiderOracleBrewService`
- `DragonRiderOracleBrewToggleDoctrine.java: DragonRiderOracleBrewToggleDoctrine`
- `package-info.java`
- Direct public/protected methods include: getFeatureName, setFeatureName, getRelicVault, setRelicVault, getExecutionContext, setExecutionContext, isToggled, setToggled, isEvaluated, setEvaluated.

## Connections
- This folder belongs under `dragon-rider-strategy-oracle-brew/src/main/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.RelicVault`, `org.dragonrider.core.ToggleContext`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.strategy.RevolvingDoctrine`.
- External imports visible in direct Java files include `java.io.IOException`, `java.io.InputStream`, `java.io.Serializable`, `java.util.Arrays`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`, `java.util.StringJoiner`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
