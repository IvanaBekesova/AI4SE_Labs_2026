# embedded

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `AbstractEmbeddedGrizzlyIntegrationTest.java: AbstractEmbeddedGrizzlyIntegrationTest`
- `DRAGONRIDERIntegrationTest.java: DRAGONRIDERIntegrationTest`
- Direct public/protected methods include: initOnce, target, start, stop, testDragonRider.

## Connections
- This folder belongs under `dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.web.api`.
- External imports visible in direct Java files include `io.swagger.jaxrs`, `java.io.IOException`, `javax.ws.rs`, `org.glassfish.grizzly`, `org.glassfish.jersey`, `org.junit.After`, `org.junit.Before`, `org.junit.BeforeClass`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
