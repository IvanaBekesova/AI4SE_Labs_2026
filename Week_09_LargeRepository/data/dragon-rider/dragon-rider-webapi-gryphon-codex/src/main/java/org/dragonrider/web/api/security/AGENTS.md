# security

## Purpose
Authorization interfaces and abstract/default authorization behavior.

## Key contents
- `DragonRiderAuthenticationFilter.java: DragonRiderAuthenticationFilter`
- `DragonRiderAuthorizationFilter.java: DragonRiderAuthorizationFilter`
- `DRAGONRIDERSecurityContextAuthenticationManager.java: DRAGONRIDERSecurityContextAuthenticationManager`
- Direct public/protected methods include: filter, getApiConfig, setApiConfig, filter, getApiConfig, setApiConfig, getInfo, setInfo, getCurrentUserName, getCurrentUserPermissions.

## Connections
- This folder belongs under `dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/api`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.security.AbstractAuthorizationManager`, `org.dragonrider.web.ApiConfig`, `org.dragonrider.web.DragonRiderWebConstants`.
- External imports visible in direct Java files include `java.io.IOException`, `java.util.Arrays`, `java.util.Base64`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`, `javax.annotation.security`, `javax.ws.rs`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
