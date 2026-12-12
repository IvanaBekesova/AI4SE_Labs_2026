# parser

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `FeatureXmlParserTest.java: FeatureXmlParserTest`
- `ParameterUtilsTest.java: ParameterUtilsTest`
- `XmlParserTest.java: XmlParserTest`
- Direct public/protected methods include: testLoaderXMLFile, testSaxException, testNullFile, testLoaderRequiredUid, testLoaderRequiredEnable, testLoaderLoadInvalidStream, importThenExport, importThenExportFeatures2, importThenExportALL, testPropertiesParsing.

## Connections
- This folder belongs under `dragon-rider-core/src/test/java/org/dragonrider/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.conf.XmlConfig`, `org.dragonrider.conf.XmlParser`, `org.dragonrider.conf.XmlParserErrorHandler`, `org.dragonrider.core.Feature`, `org.dragonrider.property.Property`, `org.dragonrider.property.PropertyLogLevel`, `org.dragonrider.utils.MappingUtil`.
- External imports visible in direct Java files include `java.io.ByteArrayInputStream`, `java.io.IOException`, `java.io.InputStream`, `java.lang.reflect`, `java.util.HashMap`, `java.util.Map`, `org.junit.Assert`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
