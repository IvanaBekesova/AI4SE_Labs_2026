# taglib

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `FeatureTagEnableTest.java: FeatureTagEnableTest`
- Direct public/protected methods include: setUp, it_should_render_feature_using_current_execution_context, it_should_render_feature_using_new_execution_context_because_of_http_session_sharing.

## Connections
- This folder belongs under `dragon-rider-web/src/test/java/org/dragonrider/web`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.ToggleContext`, `org.dragonrider.web.embedded`.
- External imports visible in direct Java files include `javax.servlet.jsp`, `org.junit.Assert`, `org.junit.Before`, `org.junit.Test`, `org.mockito.ArgumentCaptor`, `org.mockito.Mockito`, `org.springframework.mock`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
