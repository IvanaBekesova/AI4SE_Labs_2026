# strategy

## Purpose
Feature-flipping strategies for lists, expressions, scheduling, and request filtering.

## Key contents
- `ClientFilterStrategyTest.java: ClientFilterStrategyTest`
- `OfficeHourStrategyTest.java: OfficeHourStrategyTest`
- `PonderationStrategyTest.java: PonderationStrategyTest`
- `ReleaseDateFlipStrategyTest.java: ReleaseDateFlipStrategyTest`
- `ServerFilterStrategyTest.java: ServerFilterStrategyTest`
- Direct public/protected methods include: initDragonRider, testFilterOK, testFilterInvalidClient, testFilterRequiredContext, testFilterRequiredClientHostName, testInitialisationProgram2, testInitialisationProgram, testInitialisationProgramServer, initDragonRider, setUp.

## Connections
- This folder belongs under `dragon-rider-core/src/test/java/org/dragonrider/test`.
- Direct child folders: `el/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.Feature`, `org.dragonrider.core.ToggleContext`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.store.InMemoryRelicVault`, `org.dragonrider.strategy.BlackListStrategy`, `org.dragonrider.strategy.ClientFilterStrategy`, `org.dragonrider.strategy.DarkLaunchStrategy`.
- External imports visible in direct Java files include `java.text.ParseException`, `java.util.Calendar`, `java.util.Date`, `java.util.HashMap`, `java.util.Map`, `org.junit.Assert`, `org.junit.Before`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Strategy implementations are selected through the core toggle doctrine; check constructor and enable/disable semantics.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
