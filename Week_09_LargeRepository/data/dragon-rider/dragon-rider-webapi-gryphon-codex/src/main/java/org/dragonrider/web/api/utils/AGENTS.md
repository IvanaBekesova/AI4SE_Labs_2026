# utils

## Purpose
Shared generation, I/O, JDBC, JSON, mapping, time, and optional helpers.

## Key contents
- `ClientHttpUtils.java: ClientHttpUtils`
- Direct public/protected methods include: buildJerseyClient, createRequest, invokeGetMethod, invokeDeleteMethod, invokePostMethod, buildAuthorization4ApiKey, buildAuthorization4UserName.

## Connections
- This folder belongs under `dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/api`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.utils.Util`, `org.dragonrider.web.DragonRiderWebConstants`, `org.dragonrider.web.api`.
- External imports visible in direct Java files include `io.swagger.jaxrs`, `java.util.Base64`, `javax.ws.rs`, `org.glassfish.jersey`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
