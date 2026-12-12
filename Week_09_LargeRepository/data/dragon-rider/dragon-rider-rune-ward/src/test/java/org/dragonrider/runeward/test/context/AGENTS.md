# context

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `ContextService.java: ContextService`
- `ContextServiceEnglishImpl.java: ContextServiceEnglishImpl`
- `ContextServiceFrenchImpl.java: ContextServiceFrenchImpl`
- `ContextStrategy.java: ContextStrategy`
- `package-info.java`
- Direct public/protected methods include: sayHelloWithThreadLocal, sayHelloWithParameter, sayHelloWithThreadLocal, sayHelloWithParameter, evaluate.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.RelicVault`, `org.dragonrider.core.ToggleContext`, `org.dragonrider.runeward.ContextLocation`, `org.dragonrider.runeward.Flip`, `org.dragonrider.strategy.RevolvingDoctrine`.
- External imports visible in direct Java files include `org.springframework.stereotype`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
