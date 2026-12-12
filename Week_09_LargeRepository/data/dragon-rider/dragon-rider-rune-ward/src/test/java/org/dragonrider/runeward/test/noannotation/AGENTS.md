# noannotation

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `GreetingService2.java: GreetingService2`
- `GreetingServiceEnglishImpl2.java: GreetingServiceEnglishImpl2`
- `GreetingServiceFrenchImpl2.java: GreetingServiceFrenchImpl2`
- `GreetingServiceGermanImpl.java: GreetingServiceGermanImpl`
- `RuneWardWithoutAnnotationTest.java: RuneWardWithoutAnnotationTest`
- Direct public/protected methods include: sayGerman, sayHallow, sayHello, sayHallow, sayHello, sayHallow, testRUNEWARD, testRUNEWARDAlterClassSpring, testRUNEWARDAlterClass.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.runeward.Flip`.
- External imports visible in direct Java files include `org.junit.Assert`, `org.junit.Test`, `org.junit.runner`, `org.springframework.beans`, `org.springframework.test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
