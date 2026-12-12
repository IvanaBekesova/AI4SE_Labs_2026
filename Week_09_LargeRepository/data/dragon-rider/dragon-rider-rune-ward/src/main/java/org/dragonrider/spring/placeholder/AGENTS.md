# placeholder

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonRiderPropertiesPlaceHolderConfigurer.java: DragonRiderPropertiesPlaceHolderConfigurer`
- `package-info.java`
- `PropertiesPlaceHolderBeanDefinitionVisitor.java: PropertiesPlaceHolderBeanDefinitionVisitor`
- Direct public/protected methods include: postProcessBeanFactory, setBeanName, setBeanFactory, getDragonRider, setDragonRider, getOrder, setOrder, getBeanName, getBeanFactory, getId.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/main/java/org/dragonrider/spring`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.Feature`, `org.dragonrider.exception.FeatureNotFoundException`, `org.dragonrider.exception.PropertyNotFoundException`, `org.dragonrider.property.Property`.
- External imports visible in direct Java files include `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`, `org.apache.commons`, `org.slf4j.Logger`, `org.slf4j.LoggerFactory`, `org.springframework.beans`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
