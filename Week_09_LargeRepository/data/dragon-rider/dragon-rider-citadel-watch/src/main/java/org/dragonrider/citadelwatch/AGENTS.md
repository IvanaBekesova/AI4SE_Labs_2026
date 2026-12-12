# citadelwatch

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DRAGONRIDERMBean.java: DRAGONRIDERMBean`
- `package-info.java`
- `RelicVaultMBean.java: RelicVaultMBean`
- `RelicVaultMBeanSpring.java: RelicVaultMBeanSpring`
- Direct public/protected methods include: getFeaturesStatus, enableFeature, disableFeature, getPermissions, grantRoleOnFeature, removeAuthRoleFromFeature, getDragonRider, setDragonRider, enable, disable.

## Connections
- This folder belongs under `dragon-rider-citadel-watch/src/main/java/org/dragonrider`.
- Direct child folders: `client/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`.
- External imports visible in direct Java files include `java.util.Collection`, `java.util.HashMap`, `java.util.Map`, `java.util.Set`, `org.springframework.beans`, `org.springframework.jmx`, `org.springframework.stereotype`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
