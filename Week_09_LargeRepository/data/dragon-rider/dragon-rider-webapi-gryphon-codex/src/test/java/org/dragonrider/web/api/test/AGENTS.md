# test

## Purpose
JUnit test support and test fixtures for this package hierarchy.

## Key contents
- `ApiKeyBeanTest.java: ApiKeyBeanTest`
- `Base64EncodingTest.java: Base64EncodingTest`
- `JacksonMarshallingTest.java: JacksonMarshallingTest`
- `SampleDragonRiderJersey2Application.java: SampleDragonRiderJersey2Application`
- Direct public/protected methods include: ApiKeyinit, testProduceHTTBasicHeader, init, testMarshall, getWebApiConfiguration.

## Connections
- This folder belongs under `dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api`.
- Direct child folders: `embedded/`, `filter/`, `it/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.web.ApiConfig`, `org.dragonrider.web.api`.
- External imports visible in direct Java files include `com.fasterxml.jackson`, `java.io.IOException`, `java.util.Base64`, `java.util.Date`, `org.junit.Assert`, `org.junit.BeforeClass`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
