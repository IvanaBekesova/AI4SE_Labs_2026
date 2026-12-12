# heraldhall

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `AbstractCommandLineTest.java: AbstractCommandLineTest`
- `AnsiTerminalTest.java: AnsiTerminalTest`
- `ParserTest.java: ParserTest`
- `TestConnected.java: TestConnected`
- `TestNotConnected.java: TestNotConnected`

## Connections
- This folder belongs under `dragon-rider-herald-hall/src/test/java/org/dragonrider`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.heraldhall.ansi`, `org.dragonrider.heraldhall.util`, `org.dragonrider.security.AuthorizationsManager`.
- External imports visible in direct Java files include `java.io.ByteArrayOutputStream`, `java.io.PrintStream`, `java.lang.reflect`, `java.util.HashSet`, `java.util.Set`, `org.apache.commons`, `org.junit.AfterClass`, `org.junit.Assert`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
