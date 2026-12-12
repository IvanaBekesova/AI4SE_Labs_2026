# api

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonRiderJacksonMapper.java: DragonRiderJacksonMapper`
- `DragonRiderSwaggerConfiguration.java: DragonRiderSwaggerConfiguration`
- `package-info.java`
- Direct public/protected methods include: getContext, getBeanConfig.

## Connections
- This folder belongs under `dragon-rider-webapi/src/main/java/org/dragonrider/web`.
- Direct child folders: `resources/`, `security/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.utils.json`.
- External imports visible in direct Java files include `com.fasterxml.jackson`, `io.swagger.config`, `io.swagger.jaxrs`, `javax.ws.rs`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
