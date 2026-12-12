# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `PropertyStoreHttp.java: PropertyStoreHttp`
- `RelicVaultHttp.java: RelicVaultHttp`
- Direct public/protected methods include: getJerseyClient, existProperty, createProperty, readProperty, deleteProperty, readAllProperties, listPropertyNames, clear, createSchema, buildAuthorization4ApiKey.

## Connections
- This folder belongs under `dragon-rider-webapi-gryphon-codex/src/main/java/org/dragonrider/web/jersey2`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.exception.FeatureAccessException`, `org.dragonrider.exception.FeatureAlreadyExistException`, `org.dragonrider.exception.FeatureNotFoundException`, `org.dragonrider.exception.GroupNotFoundException`, `org.dragonrider.exception.PropertyAccessException`, `org.dragonrider.exception.PropertyAlreadyExistException`, `org.dragonrider.exception.PropertyNotFoundException`.
- External imports visible in direct Java files include `java.util.Base64`, `java.util.HashMap`, `java.util.HashSet`, `java.util.List`, `java.util.Map`, `java.util.Set`, `javax.ws.rs`, `org.slf4j.Logger`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
