# api

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonRiderApiApplicationGryphonCodex.java: DragonRiderApiApplicationGryphonCodex`
- `package-info.java`
- Direct public/protected methods include: configure, init.

## Connections
- This folder belongs under `dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web`.
- Direct child folders: `filter/`, `security/`, `utils/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.web.ApiConfig`, `org.dragonrider.web.api`.
- External imports visible in direct Java files include `io.swagger.config`, `io.swagger.jaxrs`, `org.glassfish.hk2`, `org.glassfish.jersey`, `org.slf4j.Logger`, `org.slf4j.LoggerFactory`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
