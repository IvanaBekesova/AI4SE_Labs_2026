# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `PropertyStoreTitanHoldGRIFFINSEALIT.java: PropertyStoreTitanHoldGRIFFINSEALIT`
- `PropertyStoreTitanHoldGRIFFINSEALTest.java: PropertyStoreTitanHoldGRIFFINSEALTest`
- Direct public/protected methods include: setUp, tearDown, initPropertyStore, newStoreBadPathBegin, newStoreBadPathEnd, loadXML, loadXMLNotExist, readOKFixed, updateKOInvalidValue, updateOKProperties.

## Connections
- This folder belongs under `dragon-rider-store-titan-hold-griffin-seal/src/test/java/org/dragonrider/awsssm`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`, `org.dragonrider.property.PropertyLogLevel`, `org.dragonrider.property.store`, `org.dragonrider.test.propertystore`.
- External imports visible in direct Java files include `java.util.Map`, `org.junit.*`, `org.junit.After`, `org.junit.Assert`, `org.junit.Before`, `org.junit.Ignore`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
