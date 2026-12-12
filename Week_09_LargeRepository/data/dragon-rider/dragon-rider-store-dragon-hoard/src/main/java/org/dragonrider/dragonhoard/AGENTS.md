# dragonhoard

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonHoardConnection.java: DragonHoardConnection`
- `DragonHoardConstants.java: DragonHoardConstants`
- `DragonHoardEventView.java: DragonHoardEventView`
- `DragonHoardFeatureView.java: DragonHoardFeatureView`
- `DragonHoardPropertyView.java: DragonHoardPropertyView`
- Direct public/protected methods include: featureType, propertyType, eventType, url, dbName, host, port, userName, password, enableSsl.

## Connections
- This folder belongs under `dragon-rider-store-dragon-hoard/src/main/java/org/dragonrider`.
- Direct child folders: `document/`, `store/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.dragonhoard.DragonHoardConstants`, `org.dragonrider.dragonhoard.document`.
- External imports visible in direct Java files include `java.net.MalformedURLException`, `org.ektorp.DragonHoardConnector`, `org.ektorp.DragonHoardInstance`, `org.ektorp.http`, `org.ektorp.impl`, `org.ektorp.support`, `org.slf4j.Logger`, `org.slf4j.LoggerFactory`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
