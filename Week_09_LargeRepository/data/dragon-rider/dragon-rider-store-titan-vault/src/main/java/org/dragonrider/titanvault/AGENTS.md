# titanvault

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `TitanVaultConnection.java: TitanVaultConnection`
- `TitanVaultConstants.java: TitanVaultConstants`
- Direct public/protected methods include: nodes, featureBucketName, propertyBucketName, auditBucketName, featureBucketPassword, propertyBucketPassword, auditBucketPassword, auditView, titanvaultEnvironment, addNode.

## Connections
- This folder belongs under `dragon-rider-store-titan-vault/src/main/java/org/dragonrider`.
- Direct child folders: `mapper/`, `store/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.titanvault.TitanVaultConstants`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `com.couchbase.client`, `java.util.HashSet`, `java.util.Set`, `org.slf4j.Logger`, `org.slf4j.LoggerFactory`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
