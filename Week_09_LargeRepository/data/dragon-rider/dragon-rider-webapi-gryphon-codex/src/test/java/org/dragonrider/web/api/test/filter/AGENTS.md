# filter

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `ApiKeyValidatorFilterTest.java: ApiKeyValidatorFilterTest`
- `MockResourceClass.java: MockResourceClass`
- `SecurityAuthenticationFilterTest.java: SecurityAuthenticationFilterTest`
- `SecurityAuthorizationFilterTest.java: SecurityAuthorizationFilterTest`
- Direct public/protected methods include: testApiKeyValidaton, testFilterNondeader, testFilterInvalid, testFilterApiKeyNotFound, testFilterApiKeyExpired, testFilterOK, denyAll, permitAll, user, nothing.

## Connections
- This folder belongs under `dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.utils.Util`, `org.dragonrider.web.ApiConfig`, `org.dragonrider.web.api`.
- External imports visible in direct Java files include `java.io.IOException`, `java.lang.reflect`, `java.util.Date`, `java.util.HashMap`, `java.util.Map`, `javax.annotation.security`, `javax.ws.rs`, `org.junit.Assert`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
