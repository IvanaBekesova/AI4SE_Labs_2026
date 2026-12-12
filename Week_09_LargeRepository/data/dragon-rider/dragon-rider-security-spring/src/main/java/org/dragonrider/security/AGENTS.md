# security

## Purpose
Authorization interfaces and abstract/default authorization behavior.

## Key contents
- `package-info.java`
- `SpringSecurityAuthorisationManager.java: SpringSecurityAuthorisationManager`
- Direct public/protected methods include: getCurrentUserPermissions, listAllPermissions, getCurrentUserName.

## Connections
- This folder belongs under `dragon-rider-security-spring/src/main/java/org/dragonrider`.
- External imports visible in direct Java files include `java.util.LinkedHashSet`, `java.util.Set`, `org.springframework.security`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
