# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `AbstractPropertyStore.java: AbstractPropertyStore`
- `EstateLedger.java: EstateLedger`
- `InMemoryPropertyStore.java: InMemoryPropertyStore`
- `JdbcPropertyMapper.java: JdbcPropertyMapper`
- `package-info.java`
- `PropertyStore.java: PropertyStore`
- Direct public/protected methods include: importPropertiesFromXmlFile, isEmpty, toJson, assertPropertyExist, assertPropertyNotExist, assertPropertyNotNull, updateProperty, importProperties, readProperty, createSchema.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider/property`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.conf.XmlConfig`, `org.dragonrider.conf.XmlParser`, `org.dragonrider.exception.PropertyAccessException`, `org.dragonrider.exception.PropertyAlreadyExistException`, `org.dragonrider.exception.PropertyNotFoundException`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`, `org.dragonrider.property.util`.
- External imports visible in direct Java files include `java.io.InputStream`, `java.sql.Connection`, `java.sql.PreparedStatement`, `java.sql.ResultSet`, `java.sql.SQLException`, `java.util.Arrays`, `java.util.Collection`, `java.util.HashSet`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
