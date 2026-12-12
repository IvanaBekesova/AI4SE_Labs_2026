# resources

## Purpose
Module resources, configuration, metadata, or static/test data consumed by the module.

## Key contents
- `dragon-rider-embedded.css`, `dragon-rider-embedded.js`, `dragon-rider-messages.properties`, `dragon-rider-messages_de.properties`, `dragon-rider-messages_en.properties`, `dragon-rider-messages_es.properties`, `dragon-rider-messages_fr.properties`, `dragon-rider-messages_ja.properties`, `dragon-rider-messages_pt_BR.properties`, `dragon-rider-monitoring.html`, `META-INF/`, `static/`, `views/`

## Connections
- This folder belongs under `dragon-rider-web/src/main`.
- Direct child folders: `META-INF/`, `static/`, `views/`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Keep resources on the classpath and reference them by relative/resource name rather than repository paths.
