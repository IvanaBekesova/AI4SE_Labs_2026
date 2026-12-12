# autowire

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `AutowiredDRAGONRIDERBeanPostProcessor.java: AutowiredDRAGONRIDERBeanPostProcessor`
- `DRAGONRIDERFeature.java: DRAGONRIDERFeature`
- `DRAGONRIDERProperty.java: DRAGONRIDERProperty`
- `package-info.java`
- Direct public/protected methods include: postProcessBeforeInitialization, postProcessAfterInitialization.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/main/java/org/dragonrider/spring`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.Feature`, `org.dragonrider.property.Property`.
- External imports visible in direct Java files include `java.lang.annotation`, `java.lang.reflect`, `java.util.ArrayList`, `java.util.Arrays`, `java.util.List`, `org.apache.commons`, `org.springframework.beans`, `org.springframework.stereotype`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
