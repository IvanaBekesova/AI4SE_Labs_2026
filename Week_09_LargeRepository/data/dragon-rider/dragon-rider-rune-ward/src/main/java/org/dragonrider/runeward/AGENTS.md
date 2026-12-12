# runeward

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `ContextLocation.java: ContextLocation`
- `FeatureAdvisor.java: FeatureAdvisor`
- `FeatureAutoProxy.java: FeatureAutoProxy`
- `Flip.java: Flip`
- `package-info.java`
- Direct public/protected methods include: invoke, check, getDragonRiderAnnotation, getFlippingContext, getExecutedClass, getExecutedBeanName, invokeAlterBean, invokeAlterClazz, getDragonRider, setDragonRider.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/main/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.ToggleContext`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.utils.MappingUtil`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `java.lang.annotation`, `java.lang.reflect`, `java.util.HashMap`, `java.util.Map`, `javax.lang.model`, `org.aopalliance.intercept`, `org.slf4j.Logger`, `org.slf4j.LoggerFactory`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
