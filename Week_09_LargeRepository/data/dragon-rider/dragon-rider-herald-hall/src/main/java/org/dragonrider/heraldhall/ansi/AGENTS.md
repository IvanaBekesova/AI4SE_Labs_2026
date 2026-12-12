# ansi

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `AnsiBackGroundColor.java: AnsiBackGroundColor`
- `AnsiConstants.java: AnsiConstants`
- `AnsiForegroundColor.java: AnsiForegroundColor`
- `AnsiTerminal.java: AnsiTerminal`
- `AnsiTextAttribute.java: AnsiTextAttribute`
- `package-info.java`
- Direct public/protected methods include: getCode, getCode, setup, foreGroundColor, textAttribute, print, logWarn, logInfo, logError, getCode.

## Connections
- This folder belongs under `dragon-rider-herald-hall/src/main/java/org/dragonrider/heraldhall`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.heraldhall.util`.
- External imports visible in direct Java files include `java.text.SimpleDateFormat`, `java.util.Date`, `org.fusesource.jansi`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
