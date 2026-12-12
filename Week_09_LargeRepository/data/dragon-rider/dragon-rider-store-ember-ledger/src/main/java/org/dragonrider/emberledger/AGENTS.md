# emberledger

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonRiderPolledConfigurationSource.java: DragonRiderPolledConfigurationSource`
- `PropertyStoreEmberLedger.java: PropertyStoreEmberLedger`
- Direct public/protected methods include: poll, getDragonRiderStore, setDragonRiderStore.

## Connections
- This folder belongs under `dragon-rider-store-ember-ledger/src/main/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.commonsconf.DragonCharter`, `org.dragonrider.commonsconf.PropertyStoreGuildCharter`, `org.dragonrider.property.Property`, `org.dragonrider.property.store`.
- External imports visible in direct Java files include `com.netflix.config`, `java.util.HashMap`, `java.util.Map`, `org.apache.commons`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
