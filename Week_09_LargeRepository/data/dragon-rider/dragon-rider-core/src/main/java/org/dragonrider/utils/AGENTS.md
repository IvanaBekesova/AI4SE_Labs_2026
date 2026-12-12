# utils

## Purpose
Shared generation, I/O, JDBC, JSON, mapping, time, and optional helpers.

## Key contents
- `GeneratorUtils.java: GeneratorUtils`
- `IOUtil.java: IOUtil`
- `JdbcUtils.java: JdbcUtils`
- `JsonUtils.java: JsonUtils`
- `MappingUtil.java: MappingUtil`
- `OptionalEx.java: OptionalEx`
- `package-info.java`
- `TimeUtils.java: TimeUtils`
- `Util.java: Util`
- Direct public/protected methods include: generateInterfaceConstantsSource, exportInterfaceConstants, generateInterfaceConstantFile, resolveHostName, isUseInetAddress, setUseInetAddress, isTableExist, executeUpdate, buildStatement, closeResultSet.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.Event`, `org.dragonrider.cache.DragonRiderCacheProxy`, `org.dragonrider.core.Feature`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.exception.FeatureAccessException`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`.
- External imports visible in direct Java files include `java.awt.Color`, `java.io.ByteArrayInputStream`, `java.io.File`, `java.io.FileWriter`, `java.io.IOException`, `java.io.InputStream`, `java.lang.reflect`, `java.net.InetAddress`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
