# filter

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `ApiKey.java: ApiKey`
- `ApiKeyValidatorFilter.java: ApiKeyValidatorFilter`
- `JerseyApplicationEventListener.java: JerseyApplicationEventListener`
- `JerseyRequestEventListener.java: JerseyRequestEventListener`
- Direct public/protected methods include: getUserId, setUserId, getValue, setValue, getExpirationTime, setExpirationTime, filter, getValidApiKeysMap, setValidApiKeysMap, onEvent.

## Connections
- This folder belongs under `dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/api`.
- External imports visible in direct Java files include `java.io.IOException`, `java.util.Date`, `java.util.Map`, `javax.ws.rs`, `org.glassfish.jersey`, `org.slf4j.Logger`, `org.slf4j.LoggerFactory`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
