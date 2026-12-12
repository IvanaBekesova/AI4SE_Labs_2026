# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `DragonRiderEnvironmentRepository.java: DragonRiderEnvironmentRepository`
- `DragonRiderPropertyStoreSpringConfig.java: DragonRiderPropertyStoreSpringConfig`
- Direct public/protected methods include: findOne, existProperty, readProperty, readAllProperties, listPropertyNames, clear, createProperty, deleteProperty.

## Connections
- This folder belongs under `dragon-rider-store-spring-sky-charter/src/main/java/org/dragonrider/spring/skycharter`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.property.Property`, `org.dragonrider.property.store`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`, `org.springframework.cloud`, `org.springframework.core`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
