# limit

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `InvalidParameter.java: InvalidParameter`
- Direct public/protected methods include: testInvalidParameter, proceed, getThis, getStaticPart, getArguments, getMethod.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.runeward.FeatureAdvisor`, `org.dragonrider.runeward.Flip`.
- External imports visible in direct Java files include `java.lang.reflect`, `org.aopalliance.intercept`, `org.junit.Ignore`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
