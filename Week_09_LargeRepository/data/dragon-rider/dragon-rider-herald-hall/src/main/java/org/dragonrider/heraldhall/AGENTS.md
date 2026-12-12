# heraldhall

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonRiderHeraldHallDisplay.java: DragonRiderHeraldHallDisplay`
- `DragonRiderHeraldHallOptions.java: DragonRiderHeraldHallOptions`
- `DragonRiderHeraldHallProcessor.java: DragonRiderHeraldHallProcessor`
- `MainHeraldHall.java: MainHeraldHall`
- `package-info.java`
- Direct public/protected methods include: connectOptions, enableFeatureOptions, enableGroupOptions, grantOptions, addGroupOptions, propertyOptions.

## Connections
- This folder belongs under `dragon-rider-herald-hall/src/main/java/org/dragonrider`.
- Direct child folders: `ansi/`, `util/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.heraldhall.DragonRiderHeraldHallDisplay`, `org.dragonrider.heraldhall.DragonRiderHeraldHallOptions`, `org.dragonrider.heraldhall.ansi`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`.
- External imports visible in direct Java files include `java.io.BufferedReader`, `java.io.InputStreamReader`, `java.math.BigDecimal`, `java.math.BigInteger`, `java.util.HashMap`, `java.util.LinkedHashMap`, `java.util.Map`, `java.util.Set`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
