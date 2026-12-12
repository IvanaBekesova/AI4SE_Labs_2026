# taglib

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `AbstractFeatureTag.java: AbstractFeatureTag`
- `FeatureTagDisable.java: FeatureTagDisable`
- `FeatureTagEnable.java: FeatureTagEnable`
- `package-info.java`
- Direct public/protected methods include: displayError, doStartTag, eval, getFeatureid, setFeatureid, getDragonRiderAttributeName, isShareHttpSession, setShareHttpSession, getVar, setVar.

## Connections
- This folder belongs under `dragon-rider-web/src/main/java/org/dragonrider/web`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.core.ToggleContext`, `org.dragonrider.web.embedded`.
- External imports visible in direct Java files include `java.io.IOException`, `java.util.Map`, `javax.servlet.jsp`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
