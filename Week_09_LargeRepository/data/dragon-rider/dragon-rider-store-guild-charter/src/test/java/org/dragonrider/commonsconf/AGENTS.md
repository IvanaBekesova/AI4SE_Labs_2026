# commonsconf

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonCharterTest.java: DragonCharterTest`
- `GuildCharterWithPropertyStoreTest.java: GuildCharterWithPropertyStoreTest`
- `PropertyStoreGuildCharterTest.java: PropertyStoreGuildCharterTest`
- Direct public/protected methods include: initCommonsConfWithDragonRider, testSubSet, testgetPropertiesByKey, testNullValues, testAddProperty, testAddPropertyDirect, testSetPropertyOK, testSetPropertyKO, testClearProperty, testClear.

## Connections
- This folder belongs under `dragon-rider-store-guild-charter/src/test/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.exception.InvalidPropertyTypeException`, `org.dragonrider.exception.PropertyNotFoundException`, `org.dragonrider.property.Property`, `org.dragonrider.property.PropertyLogLevel`, `org.dragonrider.property.store`, `org.dragonrider.test.propertystore`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `java.math.BigDecimal`, `java.math.BigInteger`, `java.util.Arrays`, `java.util.Iterator`, `java.util.List`, `java.util.Properties`, `org.apache.commons`, `org.junit.Assert`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
