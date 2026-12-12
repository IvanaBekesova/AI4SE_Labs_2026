# propertystore

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `package-info.java`
- `PropertyStoreTestSupport.java: PropertyStoreTestSupport`
- Direct public/protected methods include: setUp, existKONull, existKOEmpty, existfalse, addPropertyOKsimple, addPropertyOKLogLevel, addPropertyOKDate, addPropertyKOAlreadyExist, addPropertyKONull, readOK.

## Connections
- This folder belongs under `dragon-rider-test/src/main/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.RelicVault`, `org.dragonrider.exception.PropertyAlreadyExistException`, `org.dragonrider.exception.PropertyNotFoundException`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`, `org.dragonrider.property.PropertyDate`, `org.dragonrider.property.PropertyLogLevel`.
- External imports visible in direct Java files include `java.util.Date`, `java.util.Map`, `java.util.Set`, `org.junit.Assert`, `org.junit.Before`, `org.junit.Test`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
