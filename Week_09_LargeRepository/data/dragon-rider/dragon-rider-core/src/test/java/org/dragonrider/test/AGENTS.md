# test

## Purpose
JUnit test support and test fixtures for this package hierarchy.

## Key contents
- `AbstractDragonRiderTest.java: AbstractDragonRiderTest`
- `AssertDragonRider.java: AssertDragonRider`
- `DefinedPermissionSecurityManager.java: DefinedPermissionSecurityManager`
- `DragonRider_autocreate_multithreaded_Test.java: DragonRider_autocreate_multithreaded_Test`
- `DragonRiderInitializationTest.java: DragonRiderInitializationTest`
- `DragonRiderTest.java: DragonRiderTest`
- `FeatureTest.java: FeatureTest`
- `TestConstantsDragonRider.java: TestConstantsDragonRider`
- Direct public/protected methods include: setUp, testMock, getCurrentUserPermissions, listAllPermissions, getCurrentUserName, initDragonRider, autoCreateFeatureCheckTest, autoCreateFeatureEnableTest, autoCreateFeatureDisnableTest, create.

## Connections
- This folder belongs under `dragon-rider-core/src/test/java/org/dragonrider`.
- Direct child folders: `audit/`, `parser/`, `property/`, `security/`, `store/`, `strategy/`, `utils/`, `web/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventPublisher`, `org.dragonrider.audit.proxy`, `org.dragonrider.audit.repository`, `org.dragonrider.cache.InMemoryCacheManager`, `org.dragonrider.core.Feature`.
- External imports visible in direct Java files include `java.io.IOException`, `java.util.ArrayList`, `java.util.Arrays`, `java.util.Date`, `java.util.HashMap`, `java.util.HashSet`, `java.util.List`, `java.util.Map`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
