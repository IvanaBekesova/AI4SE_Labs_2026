# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `DBObjectBuilderTest.java: DBObjectBuilderTest`
- `PropertyStoreMongoCollectionCore1Test.java: PropertyStoreMongoCollectionCore1Test`
- `RelicVaultMongoCollectionCore1Test.java: RelicVaultMongoCollectionCore1Test`
- Direct public/protected methods include: tesDBBuilder, testMongoEventMapper, initPropertyStore, testInit, initStore, emptyListAttributes.

## Connections
- This folder belongs under `dragon-rider-store-shaman-scroll-v3/src/test/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.core.RelicVault`, `org.dragonrider.mongo.mapper`, `org.dragonrider.mongo.store`, `org.dragonrider.property.store`, `org.dragonrider.test.propertystore`.
- External imports visible in direct Java files include `com.github.fakemongo`, `com.mongodb.MongoClient`, `com.mongodb.MongoCredential`, `com.mongodb.ServerAddress`, `com.mongodb.client`, `java.net.UnknownHostException`, `java.util.Arrays`, `org.bson.Document`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
