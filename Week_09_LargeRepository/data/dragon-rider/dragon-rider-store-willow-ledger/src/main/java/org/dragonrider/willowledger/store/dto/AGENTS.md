# dto

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `HitCountDto.java: HitCountDto`
- Direct public/protected methods include: getColumnName, setColumnName, getHitcount, setHitcount.

## Connections
- This folder belongs under `dragon-rider-store-willow-ledger/src/main/java/org/dragonrider/willowledger/store`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.MutableHitCount`.
- External imports visible in direct Java files include `java.io.Serializable`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
