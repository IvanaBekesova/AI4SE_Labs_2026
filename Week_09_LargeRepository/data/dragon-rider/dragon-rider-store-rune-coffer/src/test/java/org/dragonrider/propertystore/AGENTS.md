# propertystore

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `PropertyStoreRuneCofferTest.java: PropertyStoreRuneCofferTest`
- `PropertyStoreRuneCofferTestRICache.java: PropertyStoreRuneCofferTestRICache`
- Direct public/protected methods include: setUp, initPropertyStore, testRequired, existKONull, existKOEmpty, existfalse, addPropertyOKsimple, addPropertyOKLogLevel, addPropertyOKDate, addPropertyKOAlreadyExist.

## Connections
- This folder belongs under `dragon-rider-store-rune-coffer/src/test/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.RelicVault`, `org.dragonrider.exception.PropertyAlreadyExistException`, `org.dragonrider.exception.PropertyNotFoundException`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`, `org.dragonrider.property.PropertyDate`, `org.dragonrider.property.PropertyLogLevel`, `org.dragonrider.property.store`.
- External imports visible in direct Java files include `java.util.Date`, `java.util.Map`, `java.util.Set`, `org.jsr107.ri`, `org.junit.Assert`, `org.junit.Before`, `org.junit.Test`, `org.ravenroost.jsr107`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
