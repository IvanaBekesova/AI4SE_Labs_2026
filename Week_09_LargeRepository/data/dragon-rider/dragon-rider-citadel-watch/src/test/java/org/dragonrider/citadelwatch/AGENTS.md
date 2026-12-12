# citadelwatch

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DRAGONRIDERMBeanTest.java: DRAGONRIDERMBeanTest`
- `SampleCITADELWATCH.java: SampleCITADELWATCH`
- Direct public/protected methods include: setUp, tearDown, should_retrieve_features_status, should_retrieve_changed_features_status, should_enable_feature, should_disable_feature, should_get_feature_auth_roles, defaultInitialisation, should_add_auth_role_to_feature, should_remove_auth_role_from_feature.

## Connections
- This folder belongs under `dragon-rider-citadel-watch/src/test/java/org/dragonrider`.
- Direct child folders: `client/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.test.AssertDragonRider`.
- External imports visible in direct Java files include `java.lang.management`, `java.util.Map`, `java.util.Set`, `javax.management.MBeanServer`, `javax.management.MBeanServerConnection`, `javax.management.MalformedObjectNameException`, `javax.management.ObjectName`, `javax.management.remote`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
