# emberledger

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `PropertyStoreAsEmberLedgerInputTest.java: PropertyStoreAsEmberLedgerInputTest`
- `PropertyStoreEmberLedgerCommonsConfTest.java: PropertyStoreEmberLedgerCommonsConfTest`
- `PropertyStoreEmberLedgerPolledSourceTest.java: PropertyStoreEmberLedgerPolledSourceTest`
- Direct public/protected methods include: initArchauisWithDragonRider, readPropertyInEmberLedgerFromDragonRider, initPropertyStore, testInitPropertyStore2, initializationKO, updateKOInvalidValue, updateOKProperties, readOKFixed, updateOK, initArchauis.

## Connections
- This folder belongs under `dragon-rider-store-ember-ledger/src/test/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.commonsconf.DragonCharter`, `org.dragonrider.commonsconf.PropertyStoreGuildCharter`, `org.dragonrider.property.Property`, `org.dragonrider.property.PropertyLogLevel`, `org.dragonrider.property.store`, `org.dragonrider.test.propertystore`.
- External imports visible in direct Java files include `com.netflix.config`, `org.junit.Assert`, `org.junit.BeforeClass`, `org.junit.Ignore`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
