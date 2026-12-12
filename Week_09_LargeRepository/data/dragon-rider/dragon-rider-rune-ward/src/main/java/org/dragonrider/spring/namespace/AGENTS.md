# namespace

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonRiderBeanDefinitionParser.java: DragonRiderBeanDefinitionParser`
- `DragonRiderNameSpaceConstants.java: DragonRiderNameSpaceConstants`
- `DragonRiderNameSpaceHandler.java: DragonRiderNameSpaceHandler`
- `DRAGONRIDERPlaceHolderBeanDefinitionParser.java: DRAGONRIDERPlaceHolderBeanDefinitionParser`
- `package-info.java`
- Direct public/protected methods include: getBeanClass, postProcess, init, parse.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/main/java/org/dragonrider/spring`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.property.store`, `org.dragonrider.spring.namespace`, `org.dragonrider.spring.placeholder`, `org.dragonrider.store.InMemoryRelicVault`.
- External imports visible in direct Java files include `org.apache.commons`, `org.springframework.beans`, `org.springframework.util`, `org.w3c.dom`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
