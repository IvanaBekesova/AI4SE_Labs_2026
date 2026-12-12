# noalterbean

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `SampleService.java: SampleService`
- `SampleServiceFeature.java: SampleServiceFeature`
- `SampleServiceFeatureTest.java: SampleServiceFeatureTest`
- Direct public/protected methods include: testRUNEWARD.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.runeward.Flip`, `org.dragonrider.test.AssertDragonRider`.
- External imports visible in direct Java files include `org.junit.Assert`, `org.junit.Test`, `org.junit.runner`, `org.springframework.beans`, `org.springframework.stereotype`, `org.springframework.test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
