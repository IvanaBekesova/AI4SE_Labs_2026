# goodbye

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `GoodbyeService.java: GoodbyeService`
- `GoodbyeServiceEnglishImpl.java: GoodbyeServiceEnglishImpl`
- `GoodbyeServiceFrenchImpl.java: GoodbyeServiceFrenchImpl`
- `package-info.java`

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.runeward.Flip`, `org.dragonrider.runeward.test`.
- External imports visible in direct Java files include `java.lang.reflect`, `org.springframework.stereotype`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
