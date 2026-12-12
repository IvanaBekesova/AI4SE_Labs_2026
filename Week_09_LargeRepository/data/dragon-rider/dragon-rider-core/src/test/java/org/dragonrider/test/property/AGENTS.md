# property

## Purpose
Property value types, typed bean types, and property collections.

## Key contents
- `AbstractPropertyStoreJunitTest.java: AbstractPropertyStoreJunitTest`
- `CardinalPoint.java: CardinalPoint`
- `EstateLedgerErrorTest.java: EstateLedgerErrorTest`
- `EstateLedgerPrefixTest.java: EstateLedgerPrefixTest`
- `EstateLedgerSchemaTest.java: EstateLedgerSchemaTest`
- `EstateLedgerTest.java: EstateLedgerTest`
- `InMemoryPropertiesStoreTest.java: InMemoryPropertiesStoreTest`
- `MultiValuedPropertyTest.java: MultiValuedPropertyTest`
- `PropertyFactoryTest.java: PropertyFactoryTest`
- `PropertyTest.java: PropertyTest`
- Direct public/protected methods include: setUp, testEmptyStore, existKONull, existKOEmpty, existfalse, addPropertyOKsimple, addPropertyOKLogLevel, addPropertyOKDate, addPropertyKOAlreadyExist, addPropertyKONull.

## Connections
- This folder belongs under `dragon-rider-core/src/test/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.RelicVault`, `org.dragonrider.exception.InvalidPropertyTypeException`, `org.dragonrider.exception.PropertyAccessException`, `org.dragonrider.exception.PropertyAlreadyExistException`, `org.dragonrider.exception.PropertyNotFoundException`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`.
- External imports visible in direct Java files include `com.fasterxml.jackson`, `java.io.InputStream`, `java.math.BigDecimal`, `java.math.BigInteger`, `java.sql.SQLException`, `java.util.ArrayList`, `java.util.Calendar`, `java.util.Collection`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
