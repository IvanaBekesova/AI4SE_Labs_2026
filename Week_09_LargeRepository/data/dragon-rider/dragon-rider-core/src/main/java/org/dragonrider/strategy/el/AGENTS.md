# el

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `ExpressionFlipStrategy.java: ExpressionFlipStrategy`
- `ExpressionNode.java: ExpressionNode`
- `ExpressionOperator.java: ExpressionOperator`
- `ExpressionParser.java: ExpressionParser`
- `package-info.java`
- Direct public/protected methods include: init, evaluate, evalue, toString, getOperator, setOperator, getValue, setValue, getSubNodes, getChar.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider/strategy`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.core.Feature`, `org.dragonrider.core.RelicVault`, `org.dragonrider.core.ToggleContext`, `org.dragonrider.strategy.RevolvingDoctrine`.
- External imports visible in direct Java files include `java.io.Serializable`, `java.util.ArrayList`, `java.util.HashMap`, `java.util.List`, `java.util.Map`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
