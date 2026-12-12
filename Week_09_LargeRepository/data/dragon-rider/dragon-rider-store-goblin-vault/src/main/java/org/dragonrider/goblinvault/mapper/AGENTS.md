# mapper

## Purpose
Conversion and mapping interfaces/classes for properties and events.

## Key contents
- `GoblinVaultEventMapper.java: GoblinVaultEventMapper`
- `GoblinVaultFeatureMapper.java: GoblinVaultFeatureMapper`
- `GoblinVaultPropertyMapper.java: GoblinVaultPropertyMapper`
- Direct public/protected methods include: toStore, fromStore, toStore, fromStore, toStore, fromStore.

## Connections
- This folder belongs under `dragon-rider-store-goblin-vault/src/main/java/org/dragonrider/goblinvault`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.core.Feature`, `org.dragonrider.goblinvault.GoblinVaultConstants`, `org.dragonrider.mapper.EventMapper`, `org.dragonrider.mapper.FeatureMapper`, `org.dragonrider.mapper.PropertyMapper`, `org.dragonrider.property.Property`, `org.dragonrider.property.util`.
- External imports visible in direct Java files include `java.text.SimpleDateFormat`, `java.util.HashSet`, `java.util.Map`, `java.util.NavigableMap`, `java.util.Set`, `org.apache.commons`, `org.apache.hadoop`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
