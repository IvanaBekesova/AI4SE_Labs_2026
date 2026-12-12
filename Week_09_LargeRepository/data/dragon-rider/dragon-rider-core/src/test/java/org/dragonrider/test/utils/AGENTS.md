# utils

## Purpose
Shared generation, I/O, JDBC, JSON, mapping, time, and optional helpers.

## Key contents
- `ExceptionsTest.java: ExceptionsTest`
- `FeatureJsonMarshallTest.java: FeatureJsonMarshallTest`
- `GenerationUtilTest.java: GenerationUtilTest`
- `IOUtilsTest.java: IOUtilsTest`
- `JdbcTestHelper.java: JdbcTestHelper`
- `MappingUtilsTest.java: MappingUtilsTest`
- `SqlScriptRunner.java: SqlScriptRunner`
- `UtilTest.java: UtilTest`
- Direct public/protected methods include: testFeatureAccessException, testPropertyAccessException, testPropertyAccessException2, testAuditAccessException, testAuditAccessException2, testFeatureNotFound, testExceptionHandler, testExceptionHandlerInterrupted, init, testFeatureIsSerializable.

## Connections
- This folder belongs under `dragon-rider-core/src/test/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventRejectedExecutionHandler`, `org.dragonrider.audit.PublisherThreadFactory`, `org.dragonrider.cache.DragonRiderCacheProxy`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.core.ToggleContext`.
- External imports visible in direct Java files include `com.fasterxml.jackson`, `java.io.ByteArrayOutputStream`, `java.io.File`, `java.io.FileReader`, `java.io.IOException`, `java.io.LineNumberReader`, `java.io.PrintWriter`, `java.io.Reader`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
