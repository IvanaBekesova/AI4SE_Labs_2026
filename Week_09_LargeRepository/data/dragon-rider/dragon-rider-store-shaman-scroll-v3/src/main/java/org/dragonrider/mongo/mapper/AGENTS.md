# mapper

## Purpose
Conversion and mapping interfaces/classes for properties and events.

## Key contents
- `FeatureDocumentBuilder.java: FeatureDocumentBuilder`
- `MongoEventMapper.java: MongoEventMapper`
- `MongoFeatureMapper.java: MongoFeatureMapper`
- `MongoPropertyMapper.java: MongoPropertyMapper`
- `package-info.java`
- `PropertyDocumentBuilder.java: PropertyDocumentBuilder`
- Direct public/protected methods include: getFeatUid, addFeatUid, getEnable, addEnable, getDescription, addDescription, getStrategy, addStrategy, getExpression, addExpression.

## Connections
- This folder belongs under `dragon-rider-store-shaman-scroll-v3/src/main/java/org/dragonrider/mongo`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.EventConstants`, `org.dragonrider.core.Feature`, `org.dragonrider.core.ToggleDoctrine`, `org.dragonrider.mapper.EventMapper`, `org.dragonrider.mapper.FeatureMapper`, `org.dragonrider.mapper.PropertyMapper`, `org.dragonrider.mongo.ShamanScrollConstants`.
- External imports visible in direct Java files include `com.mongodb.BasicDBList`, `com.mongodb.DBObject`, `com.mongodb.util`, `java.util.ArrayList`, `java.util.HashMap`, `java.util.HashSet`, `java.util.Map`, `java.util.Set`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
