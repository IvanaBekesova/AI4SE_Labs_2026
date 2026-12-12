# proxy

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `package-info.java`
- `PropertyStoreAuditProxy.java: PropertyStoreAuditProxy`
- `RelicVaultAuditProxy.java: RelicVaultAuditProxy`
- Direct public/protected methods include: createProperty, updateProperty, deleteProperty, existProperty, readProperty, readAllProperties, listPropertyNames, isEmpty, clear, importProperties.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider/audit`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.EventBuilder`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventPublisher`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.property.Property`, `org.dragonrider.property.store`.
- External imports visible in direct Java files include `java.util.Collection`, `java.util.Map`, `java.util.Set`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
