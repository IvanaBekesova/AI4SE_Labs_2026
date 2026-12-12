# web

## Purpose
Web API configuration and provider/building support.

## Key contents
- `ApiConfig.java: ApiConfig`
- `ApiConfigBuilder.java: ApiConfigBuilder`
- `DragonRiderWebConstants.java: DragonRiderWebConstants`
- `package-info.java`
- `RuneProvider.java: RuneProvider`
- Direct public/protected methods include: createUser, createApiKey, getDragonRider, setDragonRider, getUsers, setUsers, getApiKeys, setApiKeys, getPermissions, setPermissions.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.web.DragonRiderWebConstants`.
- External imports visible in direct Java files include `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
