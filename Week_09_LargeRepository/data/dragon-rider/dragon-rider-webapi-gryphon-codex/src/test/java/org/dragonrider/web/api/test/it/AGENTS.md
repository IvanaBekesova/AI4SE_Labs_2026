# it

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `AbstractWebResourceTestIT.java: AbstractWebResourceTestIT`
- `DRAGONRIDERResource2TestIT.java: DRAGONRIDERResource2TestIT`
- `FeatureResource2DeleteTestIT.java: FeatureResource2DeleteTestIT`
- `FeatureResource2GetTestIT.java: FeatureResource2GetTestIT`
- `FeatureResource2PostTestIT.java: FeatureResource2PostTestIT`
- `FeatureResource2PutCreateTestIT.java: FeatureResource2PutCreateTestIT`
- `FeatureResource2PutUpdateAuth1TestIT.java: FeatureResource2PutUpdateAuth1TestIT`
- `FeatureResource2PutUpdateAuth2TestIT.java: FeatureResource2PutUpdateAuth2TestIT`
- `FeatureResource2PutUpdateGroup1TestIT.java: FeatureResource2PutUpdateGroup1TestIT`
- `FeatureResource2PutUpdateGroup2TestIT.java: FeatureResource2PutUpdateGroup2TestIT`
- `FeaturesResource2TestIT.java: FeaturesResource2TestIT`
- `GroupResourceTestIT.java: GroupResourceTestIT`
- Direct public/protected methods include: initDRAGONRIDER, setUp, configure, toJson, resourcedragonridergonrider, resourceStore, resourceFeatures, resourceGroups, testGet, testPostIsNotFlipped.

## Connections
- This folder belongs under `dragon-rider-webapi-gryphon-codex/src/test/java/org/dragonrider/web/api/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.Feature`, `org.dragonrider.store.InMemoryRelicVault`, `org.dragonrider.strategy.ClientFilterStrategy`, `org.dragonrider.test.AssertDragonRider`, `org.dragonrider.test.TestsDragonRiderConstants`, `org.dragonrider.utils.Util`, `org.dragonrider.utils.json`.
- External imports visible in direct Java files include `com.fasterxml.jackson`, `java.util.HashSet`, `java.util.List`, `java.util.Set`, `javax.ws.rs`, `org.glassfish.jersey`, `org.junit.Assert`, `org.junit.Before`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
