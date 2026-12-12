# console

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `CustomMessageResolver.java: CustomMessageResolver`
- `ImageProvider.java: ImageProvider`
- Direct public/protected methods include: initialize, getOrder, resolveMessage, createAbsentMessageRepresentation, getName, addImageToContext.

## Connections
- This folder belongs under `dragon-rider-web/src/main/java/org/dragonrider/web`.
- External imports visible in direct Java files include `java.awt.Graphics2D`, `java.awt.image`, `java.io.ByteArrayOutputStream`, `java.io.IOException`, `java.io.InputStream`, `java.text.MessageFormat`, `java.util.HashMap`, `java.util.Locale`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
