# json

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `CustomObjectMapperTest.java: CustomObjectMapperTest`
- `EventJsonParserTest.java: EventJsonParserTest`
- `FeatureJsonParserTest.java: FeatureJsonParserTest`
- `PropertyJsonParserTest.java: PropertyJsonParserTest`
- Direct public/protected methods include: init, testMarshaling, toJson, listAllPermissions, getCurrentUserPermissions, getCurrentUserName, testArrays, testInit, testInvalidJsonGetIllegalArgument, testSerialisation.

## Connections
- This folder belongs under `dragon-rider-utils-json/src/test/java/org/dragonrider/utils`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventBuilder`, `org.dragonrider.core.Feature`, `org.dragonrider.property.Property`, `org.dragonrider.property.util`, `org.dragonrider.security.AuthorizationsManager`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `com.fasterxml.jackson`, `java.io.ByteArrayOutputStream`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`, `org.junit.Assert`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
