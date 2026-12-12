# dragonrider

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DragonRider.java: DragonRider`
- `package-info.java`
- Direct public/protected methods include: check, checkOveridingStrategy, isAllowed, getFeatures, getProperties, enable, enableGroup, disableGroup, createFeature, createProperty.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org`.
- Direct child folders: `audit/`, `conf/`, `core/`, `exception/`, `mapper/`, `property/`, `security/`, `store/`, `strategy/`, `utils/`, `web/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.EventBuilder`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.audit.EventPublisher`, `org.dragonrider.audit.proxy`, `org.dragonrider.audit.repository`, `org.dragonrider.cache.DRAGONRIDERCacheManager`, `org.dragonrider.cache.DragonRiderCacheProxy`, `org.dragonrider.conf.XmlConfig`.
- External imports visible in direct Java files include `java.io.IOException`, `java.io.InputStream`, `java.util.Collection`, `java.util.Map`, `java.util.Set`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
