# time

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `HourInterval.java: HourInterval`
- `OfficeHourStrategy.java: OfficeHourStrategy`
- `package-info.java`
- `ReleaseDateFlipStrategy.java: ReleaseDateFlipStrategy`
- Direct public/protected methods include: init, parseIntervalsExpression, matches, evaluate, init, evaluate, setReleaseDate.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider/strategy`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.RelicVault`, `org.dragonrider.core.ToggleContext`, `org.dragonrider.strategy.RevolvingDoctrine`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `java.text.DateFormat`, `java.text.ParseException`, `java.text.SimpleDateFormat`, `java.util.ArrayList`, `java.util.Calendar`, `java.util.Date`, `java.util.HashMap`, `java.util.List`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
