# test

## Purpose
Test-source section of the Maven module.

## Key contents
- `AssertDragonRider.java: AssertDragonRider`
- `package-info.java`
- `TestsDragonRiderConstants.java: TestsDragonRiderConstants`

## Connections
- This folder belongs under `dragon-rider-test/src/main/java/org/dragonrider`.
- Direct child folders: `audit/`, `propertystore/`, `security/`, `store/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.property.Property`.
- External imports visible in direct Java files include `java.util.Map`, `java.util.Set`, `java.util.concurrent`, `org.junit.Assert`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
