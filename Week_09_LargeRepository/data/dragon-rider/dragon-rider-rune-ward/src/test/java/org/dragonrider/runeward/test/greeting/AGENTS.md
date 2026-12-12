# greeting

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `GreetingService.java: GreetingService`
- `GreetingServiceEnglishImpl.java: GreetingServiceEnglishImpl`
- `GreetingServiceFrenchImpl.java: GreetingServiceFrenchImpl`
- `GreetingServiceTest.java: GreetingServiceTest`
- `package-info.java`
- Direct public/protected methods include: sayHello, testRUNEWARD, testRUNEWARDWithParameter, testRUNEWARDWithThreadLocal, disable.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.ToggleContext`, `org.dragonrider.runeward.Flip`, `org.dragonrider.runeward.test`.
- External imports visible in direct Java files include `org.junit.After`, `org.junit.Assert`, `org.junit.Test`, `org.junit.runner`, `org.springframework.beans`, `org.springframework.stereotype`, `org.springframework.test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
