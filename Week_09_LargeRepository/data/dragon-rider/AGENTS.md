# dragon-rider

## Purpose
Repository root for the dragon-rider feature-toggle project: a Maven parent/build module that organizes core APIs, integrations, web surfaces, monitoring, and storage implementations.

## Root structure
- `pom.xml`: Maven parent POM; Java 8 build, dependency management, and child module list.
- `src/`: repository-level source/test content, when present.
- `dragon-rider-*`: Maven modules for core APIs, integrations, web surfaces, monitoring, strategies, and stores.
- Main modules: `dragon-rider-citadel-watch`, `dragon-rider-core`, `dragon-rider-herald-hall`, `dragon-rider-rune-ward`, `dragon-rider-security-spring`, `dragon-rider-store-council-seal`, `dragon-rider-store-dragon-hoard`, `dragon-rider-store-ember-forge`, `dragon-rider-store-ember-ledger`, `dragon-rider-store-goblin-vault`, `dragon-rider-store-guild-charter`, `dragon-rider-store-knot-weaver`, `dragon-rider-store-phoenix-nest`, `dragon-rider-store-raven-roost`, `dragon-rider-store-rune-coffer`, `dragon-rider-store-shaman-scroll-v3`, `dragon-rider-store-sorceress-chronicle`, `dragon-rider-store-spring-sky-charter`, `dragon-rider-store-storm-forge`, `dragon-rider-store-titan-hold-griffin-seal`, `dragon-rider-store-titan-hold-phoenix-vault`, `dragon-rider-store-titan-vault`, `dragon-rider-store-willow-ledger`, `dragon-rider-store-wyvern-spring`, `dragon-rider-strategy-oracle-brew`, `dragon-rider-test`, `dragon-rider-utils-json`, `dragon-rider-web`, `dragon-rider-webapi`, `dragon-rider-webapi-gryphon-codex`

## Key contents
- `pom.xml`, `dragon-rider-citadel-watch/`, `dragon-rider-core/`, `dragon-rider-herald-hall/`, `dragon-rider-rune-ward/`, `dragon-rider-security-spring/`, `dragon-rider-store-council-seal/`, `dragon-rider-store-dragon-hoard/`, `dragon-rider-store-ember-forge/`, `dragon-rider-store-ember-ledger/`, `dragon-rider-store-goblin-vault/`

## Connections
- This folder belongs under repository root.
- Direct child folders: `dragon-rider-citadel-watch/`, `dragon-rider-core/`, `dragon-rider-herald-hall/`, `dragon-rider-rune-ward/`, `dragon-rider-security-spring/`, `dragon-rider-store-council-seal/`, `dragon-rider-store-dragon-hoard/`, `dragon-rider-store-ember-forge/`, `dragon-rider-store-ember-ledger/`, `dragon-rider-store-goblin-vault/`, `dragon-rider-store-guild-charter/`, `dragon-rider-store-knot-weaver/`.

## Conventions and gotchas
- This is a Java 8/Maven project; run commands from this root and inspect module POMs for module-specific dependencies.
