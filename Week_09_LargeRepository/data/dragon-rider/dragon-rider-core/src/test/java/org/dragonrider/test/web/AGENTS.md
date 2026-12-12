# web

## Purpose
Web API configuration and provider/building support.

## Key contents
- `ApiConfigTest.java: ApiConfigTest`
- `package-info.java`
- Direct public/protected methods include: testApiConfig, tesApiConfigBuilder.

## Connections
- This folder belongs under `dragon-rider-core/src/test/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.utils.Util`, `org.dragonrider.web.ApiConfig`, `org.dragonrider.web.ApiConfigBuilder`.
- External imports visible in direct Java files include `java.util.HashMap`, `java.util.Set`, `org.junit.Assert`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
