# tag

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `DRAGONRIDERBeanPostProcessorTest.java: DRAGONRIDERBeanPostProcessorTest`
- `package-info.java`
- Direct public/protected methods include: testPostProcessorNullBean, testDRAGONRIDERTagOK, testDRAGONRIDERTagEmpty, testDRAGONRIDERTagAuthorisationManager, contextLocationparsing.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.runeward.ContextLocation`, `org.dragonrider.spring.autowire`.
- External imports visible in direct Java files include `org.junit.Assert`, `org.junit.Test`, `org.springframework.context`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
