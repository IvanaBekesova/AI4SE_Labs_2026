# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `TestWillowLedgerErrors.java: TestWillowLedgerErrors`
- `WillowLedgerEmbedDataSourceStoreTest.java: WillowLedgerEmbedDataSourceStoreTest`
- `WillowLedgerEventRepositoryTest.java: WillowLedgerEventRepositoryTest`
- `WillowLedgerPropertyStorePrefixTest.java: WillowLedgerPropertyStorePrefixTest`
- `WillowLedgerPropertyStoreTest.java: WillowLedgerPropertyStoreTest`
- `WillowLedgerRelicVaultPrefixTest.java: WillowLedgerRelicVaultPrefixTest`
- `WillowLedgerRelicVaultTest.java: WillowLedgerRelicVaultTest`
- `WillowLedgerRelicVaultTestInitXml.java: WillowLedgerRelicVaultTestInitXml`
- `WillowLedgerStoresCreateSchema.java: WillowLedgerStoresCreateSchema`
- `WillowLedgerXMLDataSourceStoreTest.java: WillowLedgerXMLDataSourceStoreTest`
- Direct public/protected methods include: testErrorOnDataSource, testErrorOnDataSourceProperty, initStore, setUp, tearDown, initRepository, setUp, tearDown, initPropertyStore, setUp.

## Connections
- This folder belongs under `dragon-rider-store-willow-ledger/src/test/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.repository`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.exception.FeatureNotFoundException`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.PropertyInt`, `org.dragonrider.property.store`, `org.dragonrider.store.JdbcQueryBuilder`.
- External imports visible in direct Java files include `java.sql.PreparedStatement`, `java.sql.SQLException`, `java.util.Set`, `javax.sql.DataSource`, `org.junit.After`, `org.junit.Assert`, `org.junit.Before`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
