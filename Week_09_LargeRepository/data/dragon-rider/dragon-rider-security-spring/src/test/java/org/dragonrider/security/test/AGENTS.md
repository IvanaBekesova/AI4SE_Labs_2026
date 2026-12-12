# test

## Purpose
JUnit test support and test fixtures for this package hierarchy.

## Key contents
- `FlipSecurityTests.java: FlipSecurityTests`
- `FlipSecurityTests2.java: FlipSecurityTests2`
- Direct public/protected methods include: setUp, tearDown, testIsAuthenticatedAndAuthorized, setUp, tearDown, testIsAuthenticatedAndAuthorized.

## Connections
- This folder belongs under `dragon-rider-security-spring/src/test/java/org/dragonrider/security`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.security.SpringSecurityAuthorisationManager`.
- External imports visible in direct Java files include `java.util.ArrayList`, `java.util.List`, `org.junit.After`, `org.junit.Assert`, `org.junit.Before`, `org.junit.Test`, `org.junit.runner`, `org.springframework.security`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
