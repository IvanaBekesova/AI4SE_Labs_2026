# embedded

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `ConsoleConstants.java: ConsoleConstants`
- `ConsoleOperations.java: ConsoleOperations`
- `ConsoleRenderer.java: ConsoleRenderer`
- `HeraldServlet.java: HeraldServlet`
- `package-info.java`
- Direct public/protected methods include: createFeature, updateProperty, createProperty, updateFeatureDescription, importFile, exportFile, renderPage, renderPageMonitoring, msg, renderMsgProperty.

## Connections
- This folder belongs under `dragon-rider-web/src/main/java/org/dragonrider/web`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventQueryDefinition`, `org.dragonrider.audit.repository`, `org.dragonrider.conf.XmlConfig`, `org.dragonrider.conf.XmlParser`, `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`.
- External imports visible in direct Java files include `java.io.IOException`, `java.io.InputStream`, `java.io.PrintWriter`, `java.math.BigDecimal`, `java.math.BigInteger`, `java.text.SimpleDateFormat`, `java.util.Date`, `java.util.HashMap`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
