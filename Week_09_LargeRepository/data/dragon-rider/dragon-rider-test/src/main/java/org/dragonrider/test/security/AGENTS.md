# security

## Purpose
Authorization interfaces and abstract/default authorization behavior.

## Key contents
- `DefaultAuthorisationManager.java: DefaultAuthorisationManager`
- `package-info.java`
- Direct public/protected methods include: getCurrentUserName, getCurrentUserPermissions, setCurrentUserPermissions, listAllPermissions, setAllPermissions, toJson.

## Connections
- This folder belongs under `dragon-rider-test/src/main/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.security.AuthorizationsManager`.
- External imports visible in direct Java files include `java.util.HashSet`, `java.util.Set`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
