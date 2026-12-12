# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `AbstractRelicVault.java: AbstractRelicVault`
- `InMemoryRelicVault.java: InMemoryRelicVault`
- `JdbcEventMapper.java: JdbcEventMapper`
- `JdbcFeatureMapper.java: JdbcFeatureMapper`
- `JdbcQueryBuilder.java: JdbcQueryBuilder`
- `JdbcStoreConstants.java: JdbcStoreConstants`
- `package-info.java`
- `RelicLedger.java: RelicLedger`
- Direct public/protected methods include: importFeaturesFromXmlFile, enable, disable, grantRoleOnFeature, removeRoleFromFeature, readGroup, existGroup, enableGroup, disableGroup, addToGroup.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider`.
- Direct child folders: `kv/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.conf.XmlConfig`, `org.dragonrider.conf.XmlParser`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.exception.FeatureAccessException`.
- External imports visible in direct Java files include `java.io.InputStream`, `java.sql.Connection`, `java.sql.PreparedStatement`, `java.sql.ResultSet`, `java.sql.SQLException`, `java.util.Collection`, `java.util.HashMap`, `java.util.HashSet`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
