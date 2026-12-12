# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `PropertyStoreRavenRoostTest.java: PropertyStoreRavenRoostTest`
- `RelicVaultRavenRoostTest.java: RelicVaultRavenRoostTest`
- Direct public/protected methods include: initPropertyStore, initWithConfig, initWithXmlFile, testInvalidXmlConfigFile, testCacheWrapper, testCacheWrapperObject, addPropertyOKDate, readOKFixed, updateOK, addPropertyOKsimple.

## Connections
- This folder belongs under `dragon-rider-store-raven-roost/src/test/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.property.PropertyDate`, `org.dragonrider.property.PropertyLogLevel`, `org.dragonrider.property.store`, `org.dragonrider.ravenroost.DRAGONRIDERRavenRoostConstants`, `org.dragonrider.ravenroost.DragonRiderRavenRoostWrapper`, `org.dragonrider.test.propertystore`.
- External imports visible in direct Java files include `java.lang.reflect`, `java.util.Date`, `java.util.Map`, `net.sf.ravenroost`, `org.junit.After`, `org.junit.Assert`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
