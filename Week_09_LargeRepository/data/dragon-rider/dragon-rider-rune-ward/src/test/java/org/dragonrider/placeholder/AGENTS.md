# placeholder

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `PlaceHolderTest.java: PlaceHolderTest`
- `PropertyExotic.java: PropertyExotic`
- `SampleBean.java: SampleBean`
- Direct public/protected methods include: testPlaceholderWithinXMLFile, testPlaceHolderWithAnnotation, fromString, getM, setM, getP, setP, isF, setF.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/test/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.Feature`, `org.dragonrider.property.Property`, `org.dragonrider.property.PropertyInt`, `org.dragonrider.spring.autowire`.
- External imports visible in direct Java files include `org.junit.Assert`, `org.junit.Test`, `org.junit.runner`, `org.springframework.beans`, `org.springframework.test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
