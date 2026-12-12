# security

## Purpose
Authorization interfaces and abstract/default authorization behavior.

## Key contents
- `DragonRiderSecurityContext.java: DragonRiderSecurityContext`
- `DRAGONRIDERSecurityContextHolder.java: DRAGONRIDERSecurityContextHolder`
- `package-info.java`
- Direct public/protected methods include: getUserPrincipal, getName, isUserInRole, isSecure, getAuthenticationScheme, getUserRoles, setUserRoles, getUserName, save, getSecurityContext.

## Connections
- This folder belongs under `dragon-rider-webapi/src/main/java/org/dragonrider/web/api`.
- External imports visible in direct Java files include `java.io.Serializable`, `java.security.Principal`, `java.util.HashSet`, `java.util.Set`, `javax.ws.rs`, `org.slf4j.Logger`, `org.slf4j.LoggerFactory`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
