# multi

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `AbstractPropertyList.java: AbstractPropertyList`
- `AbstractPropertyMap.java: AbstractPropertyMap`
- `AbstractPropertyMultiValued.java: AbstractPropertyMultiValued`
- `AbstractPropertySet.java: AbstractPropertySet`
- `package-info.java`
- Direct public/protected methods include: fromString, addAll, get, set, add, remove, indexOf, lastIndexOf, listIterator, subList.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider/property`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.property.Property`.
- External imports visible in direct Java files include `java.util.ArrayList`, `java.util.Arrays`, `java.util.Collection`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Iterator`, `java.util.List`, `java.util.ListIterator`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Multi-valued property types share abstractions in this package; preserve their common contracts.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
