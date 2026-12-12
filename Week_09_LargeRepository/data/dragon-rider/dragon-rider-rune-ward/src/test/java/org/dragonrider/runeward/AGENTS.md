# runeward

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `FeatureAdvisorBisTest.java: FeatureAdvisorBisTest`
- `FeatureAdvisorTest.java: FeatureAdvisorTest`
- Direct public/protected methods include: foo, testInvalid, createFeatures, disableFeatures, testAnnotatedFlippingwithalterBean, testAnnotatedFlippingwithalterClazz, testAnnotatedFlippingifqualifiedimplementationisnotthefirstclassqualifiednameinnaturalordering, testAnnotatedFlippingwithalterClazzifqualifiedimplementationisnotthefirstclassqualifiednameinnaturalordering, testAlterBeanInvokeThrowInvocationTargetExceptionNull, testAlterClazzInvokeThrowInvocationTargetExceptionNull.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/test/java/org/dragonrider`.
- Direct child folders: `cglib/`, `tag/`, `test/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.runeward.test`, `org.dragonrider.spring.namespace`.
- External imports visible in direct Java files include `java.lang.reflect`, `org.junit.After`, `org.junit.Assert`, `org.junit.Before`, `org.junit.Ignore`, `org.junit.Test`, `org.junit.runner`, `org.springframework.beans`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
