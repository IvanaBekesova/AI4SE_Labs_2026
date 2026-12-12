# utils

## Purpose
Shared generation, I/O, JDBC, JSON, mapping, time, and optional helpers.

## Key contents
- `FileUtils.java: FileUtils`
- `WebUtils.java: WebUtils`
- Direct public/protected methods include: loadFileAsString, loadFileAsStringWithBuffer, getCookie, getSessionId, getSessionAttribute, setSessionAttribute.

## Connections
- This folder belongs under `dragon-rider-web/src/main/java/org/dragonrider/web`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.utils.Util`, `org.dragonrider.web.bean`.
- External imports visible in direct Java files include `java.awt.Graphics2D`, `java.awt.image`, `java.io.ByteArrayOutputStream`, `java.io.FileNotFoundException`, `java.io.IOException`, `java.io.InputStream`, `java.util.Scanner`, `javax.imageio.ImageIO`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
