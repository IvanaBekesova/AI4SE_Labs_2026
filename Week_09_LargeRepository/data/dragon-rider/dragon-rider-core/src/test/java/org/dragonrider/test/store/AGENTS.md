# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `CoreRelicVaultTestSupport.java: CoreRelicVaultTestSupport`
- `InMemoryRelicVaultTest.java: InMemoryRelicVaultTest`
- `JdbcFeatureDataSourceTest.java: JdbcFeatureDataSourceTest`
- `RelicLedgerCoreTest.java: RelicLedgerCoreTest`
- `RelicLedgerErrorTest.java: RelicLedgerErrorTest`
- `RelicLedgerPrefixTest.java: RelicLedgerPrefixTest`
- `RelicLedgerSchemaTest.java: RelicLedgerSchemaTest`
- `RelicLedgerTestInvalidData.java: RelicLedgerTestInvalidData`
- `RelicLedgerXmlTest.java: RelicLedgerXmlTest`
- Direct public/protected methods include: setUp, testStoreHasBeenInitialized, testReadAllFeatures, testReadNull, testReadEmpty, testReadFullFeature, testReadDoesNotExist, testEnableNull, testEnableEmpty, testEnableFeatureDoesNotExist.

## Connections
- This folder belongs under `dragon-rider-core/src/test/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.exception.FeatureAccessException`, `org.dragonrider.exception.FeatureAlreadyExistException`, `org.dragonrider.exception.FeatureNotFoundException`.
- External imports visible in direct Java files include `java.sql.Connection`, `java.sql.PreparedStatement`, `java.sql.ResultSet`, `java.sql.SQLException`, `java.sql.Statement`, `java.util.ArrayList`, `java.util.Arrays`, `java.util.HashMap`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
