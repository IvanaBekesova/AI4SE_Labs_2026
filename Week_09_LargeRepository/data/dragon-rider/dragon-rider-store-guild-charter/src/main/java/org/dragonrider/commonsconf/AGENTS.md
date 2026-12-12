# commonsconf

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonCharter.java: DragonCharter`
- `PropertyStoreGuildCharter.java: PropertyStoreGuildCharter`
- Direct public/protected methods include: subset, getProperties, isEmpty, containsKey, addProperty, addPropertyDirect, setProperty, clearProperty, clear, getProperty.

## Connections
- This folder belongs under `dragon-rider-store-guild-charter/src/main/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.exception.InvalidPropertyTypeException`, `org.dragonrider.exception.PropertyAlreadyExistException`, `org.dragonrider.exception.PropertyNotFoundException`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`, `org.dragonrider.property.store`, `org.dragonrider.property.util`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `java.math.BigDecimal`, `java.math.BigInteger`, `java.util.ArrayList`, `java.util.Arrays`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Iterator`, `java.util.List`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
