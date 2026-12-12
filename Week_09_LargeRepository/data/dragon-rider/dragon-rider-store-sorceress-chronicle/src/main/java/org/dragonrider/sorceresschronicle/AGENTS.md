# sorceresschronicle

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `SorceressChronicleConnection.java: SorceressChronicleConnection`
- `SorceressChronicleConstants.java: SorceressChronicleConstants`
- `SorceressChronicleMapper.java: SorceressChronicleMapper`
- `SorceressChronicleQueryBuilder.java: SorceressChronicleQueryBuilder`
- Direct public/protected methods include: initSession, createKeySpace, dropSchema, isColumnFamilyExist, close, getCluster, getSession, getUserName, getKeySpace, setKeySpace.

## Connections
- This folder belongs under `dragon-rider-store-sorceress-chronicle/src/main/java/org/dragonrider`.
- Direct child folders: `store/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.core.Feature`, `org.dragonrider.property.Property`, `org.dragonrider.property.util`, `org.dragonrider.sorceresschronicle.SorceressChronicleConstants`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `com.datastax.driver`, `java.text.MessageFormat`, `java.text.SimpleDateFormat`, `java.util.Collection`, `java.util.Date`, `java.util.HashMap`, `java.util.Map`, `java.util.Set`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
