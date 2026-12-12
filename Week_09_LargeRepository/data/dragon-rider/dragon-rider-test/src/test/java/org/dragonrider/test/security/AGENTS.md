# security

## Purpose
Authorization interfaces and abstract/default authorization behavior.

## Key contents
- `AssertTest.java: AssertTest`
- `DefaultAuthorisationTest.java: DefaultAuthorisationTest`
- Direct public/protected methods include: initDRAGONRIDER, testUserNotAllowed, testExistProperty, testUserAllowed, testAssertThatFeatureNotFlipped, testAssertThatFeatureDoesNotHaveProperties, testAssertThatFeatureNotInGroup, eventConstant, testDefaultSecurityManager, testDefaultSecurityManagerBis.

## Connections
- This folder belongs under `dragon-rider-test/src/test/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.property.store`, `org.dragonrider.store.InMemoryRelicVault`, `org.dragonrider.test.AssertDragonRider`, `org.dragonrider.test.TestsDragonRiderConstants`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `java.lang.reflect`, `org.junit.Assert`, `org.junit.Before`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
