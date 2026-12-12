# store

## Purpose
Relic-vault implementations and JDBC/key-value store support.

## Key contents
- `PropertyStoreTitanHoldGRIFFINSEAL.java: PropertyStoreTitanHoldGRIFFINSEAL`
- Direct public/protected methods include: existProperty, createProperty, readProperty, updateProperty, deleteProperty, readAllProperties, listPropertyNames, clear, loadFromXMLFile, loadFromXMLFileStream.

## Connections
- This folder belongs under `dragon-rider-store-titan-hold-griffin-seal/src/main/java/org/dragonrider/awsssm`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.conf.XmlParser`, `org.dragonrider.exception.PropertyAlreadyExistException`, `org.dragonrider.exception.PropertyNotFoundException`, `org.dragonrider.property.EstateScroll`, `org.dragonrider.property.Property`, `org.dragonrider.property.store`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `com.amazonaws.services`, `java.io.InputStream`, `java.util.*`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
