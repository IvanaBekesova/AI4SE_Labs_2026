# cglib

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `Aspect.java: Aspect`
- `AspectConfiguration.java: AspectConfiguration`
- `FeatureAdvisorCGLIBTest.java: FeatureAdvisorCGLIBTest`
- Direct public/protected methods include: aroundRestService, createFeatures, disableFeatures, testAnnotatedFlippingwithalterBean, testAnnotatedFlippingwithalterClazz, testAnnotatedFlippingifqualifiedimplementationisnotthefirstclassqualifiednameinnaturalordering, testAnnotatedFlippingwithalterClazzifqualifiedimplementationisnotthefirstclassqualifiednameinnaturalordering, testAlterBeanInvokeThrowInvocationTargetExceptionNull, testAlterClazzInvokeThrowInvocationTargetExceptionNull, testNamespace.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.runeward.test`, `org.dragonrider.spring.namespace`.
- External imports visible in direct Java files include `java.lang.reflect`, `org.aspectj.lang`, `org.junit.*`, `org.junit.runner`, `org.springframework.beans`, `org.springframework.context`, `org.springframework.stereotype`, `org.springframework.test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
