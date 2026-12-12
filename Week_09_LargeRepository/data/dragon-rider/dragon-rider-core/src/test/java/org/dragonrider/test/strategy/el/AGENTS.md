# el

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `ExpressionFlipStategyTest.java: ExpressionFlipStategyTest`
- `ExpressionParserTest.java: ExpressionParserTest`
- Direct public/protected methods include: testExpression, testEnableC, testEnableB, testExplicitevaluate, testInit, testBlank, testExpresionA, testExpresionNotA, testExpresionAOrB, testExpresionAAndB.

## Connections
- This folder belongs under `dragon-rider-core/src/test/java/org/dragonrider/test/strategy`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.core.ToggleContext`, `org.dragonrider.strategy.el`, `org.dragonrider.test.AssertDragonRider`.
- External imports visible in direct Java files include `java.lang.reflect`, `java.util.HashMap`, `java.util.Map`, `junit.framework.TestCase`, `org.junit.Assert`, `org.junit.Test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
