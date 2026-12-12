# conf

## Purpose
XML configuration parsing for feature declarations.

## Key contents
- `package-info.java`
- `XmlConfig.java: XmlConfig`
- `XmlParser.java: XmlParser`
- `XmlParserErrorHandler.java: XmlParserErrorHandler`
- Direct public/protected methods include: getFeatures, setFeatures, getProperties, setProperties, parseConfigurationFile, parseFeaturesTag, getDocumentBuilder, exportFeatures, exportProperties, exportAll.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`, `org.dragonrider.utils.MappingUtil`.
- External imports visible in direct Java files include `java.io.ByteArrayInputStream`, `java.io.IOException`, `java.io.InputStream`, `java.lang.reflect`, `java.text.MessageFormat`, `java.util.ArrayList`, `java.util.HashMap`, `java.util.LinkedHashMap`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
