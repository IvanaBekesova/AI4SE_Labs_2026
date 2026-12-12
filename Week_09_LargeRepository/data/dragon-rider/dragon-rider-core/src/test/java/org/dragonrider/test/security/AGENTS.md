# security

## Purpose
Authorization interfaces and abstract/default authorization behavior.

## Key contents
- `AuthorizationManagementTest.java: AuthorizationManagementTest`
- Direct public/protected methods include: initDragonRider, testAllowed, testNotAllowed, testAllowedNoManager, testToJson.

## Connections
- This folder belongs under `dragon-rider-core/src/test/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.Feature`, `org.dragonrider.security.AuthorizationsManager`, `org.dragonrider.test.AbstractDragonRiderTest`.
- External imports visible in direct Java files include `java.io.IOException`, `java.util.Arrays`, `org.junit.Assert`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
