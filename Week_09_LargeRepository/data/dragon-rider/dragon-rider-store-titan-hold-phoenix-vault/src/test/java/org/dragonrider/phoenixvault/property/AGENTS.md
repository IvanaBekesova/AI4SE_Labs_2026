# property

## Purpose
Property value types, typed bean types, and property collections.

## Key contents
- `PropertyStorePhoenixVaultIT.java: PropertyStorePhoenixVaultIT`
- Direct public/protected methods include: init, clean, initPropertyStore.

## Connections
- This folder belongs under `dragon-rider-store-titan-hold-phoenix-vault/src/test/java/org/dragonrider/phoenixvault`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.phoenixvault.property`, `org.dragonrider.test.propertystore`.
- External imports visible in direct Java files include `cloud.localstack.docker`, `com.amazonaws.client`, `com.amazonaws.services`, `org.junit.AfterClass`, `org.junit.BeforeClass`, `org.junit.Ignore`, `org.junit.runner`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
