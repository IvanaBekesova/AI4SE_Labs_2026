# strategy

## Purpose
Feature-flipping strategies for lists, expressions, scheduling, and request filtering.

## Key contents
- `BlackListStrategy.java: BlackListStrategy`
- `ClientFilterStrategy.java: ClientFilterStrategy`
- `DarkLaunchStrategy.java: DarkLaunchStrategy`
- `package-info.java`
- `PonderationStrategy.java: PonderationStrategy`
- `RevolvingDoctrine.java: RevolvingDoctrine`
- `ServerFilterStrategy.java: ServerFilterStrategy`
- `WhiteListStrategy.java: WhiteListStrategy`
- Direct public/protected methods include: evaluate, init, evaluate, init, evaluate, setWeight, getInitParams, init, getInitParams, assertRequiredParameter.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider`.
- Direct child folders: `el/`, `time/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.RelicVault`, `org.dragonrider.core.ToggleContext`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.utils.IOUtil`, `org.dragonrider.utils.JsonUtils`, `org.dragonrider.utils.MappingUtil`.
- External imports visible in direct Java files include `java.io.Serializable`, `java.util.Arrays`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Strategy implementations are selected through the core toggle doctrine; check constructor and enable/disable semantics.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
