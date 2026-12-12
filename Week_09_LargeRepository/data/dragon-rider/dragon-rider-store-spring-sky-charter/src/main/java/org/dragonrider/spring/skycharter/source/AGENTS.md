# source

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonRiderBootstrapConfiguration.java: DragonRiderBootstrapConfiguration`
- `DragonRiderPropertySource.java: DragonRiderPropertySource`
- `DragonRiderPropertySourceLocator.java: DragonRiderPropertySourceLocator`
- `package-info.java`
- Direct public/protected methods include: customPropertySourceLocator, getPropertyNames, getProperty, locate.

## Connections
- This folder belongs under `dragon-rider-store-spring-sky-charter/src/main/java/org/dragonrider/spring/skycharter`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.property.Property`.
- External imports visible in direct Java files include `java.util.Map`, `org.springframework.boot`, `org.springframework.cloud`, `org.springframework.context`, `org.springframework.core`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
