# util

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `package-info.java`
- `PropertyFactory.java: PropertyFactory`
- `PropertyJsonBean.java: PropertyJsonBean`
- Direct public/protected methods include: createProperty, addFixedValue, asProperty, toString, asJson.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider/property`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.property.BasePropertyBean`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`, `org.dragonrider.property.PropertyBigDecimal`, `org.dragonrider.property.PropertyBigInteger`, `org.dragonrider.property.PropertyBoolean`, `org.dragonrider.property.PropertyByte`, `org.dragonrider.property.PropertyCalendar`.
- External imports visible in direct Java files include `java.io.Serializable`, `java.lang.reflect`, `java.math.BigDecimal`, `java.math.BigInteger`, `java.util.Calendar`, `java.util.Date`, `java.util.HashMap`, `java.util.HashSet`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
