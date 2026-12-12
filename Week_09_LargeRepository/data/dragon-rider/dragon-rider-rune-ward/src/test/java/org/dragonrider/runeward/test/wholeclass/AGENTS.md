# wholeclass

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `package-info.java`
- `WholeClassFlipping.java: WholeClassFlipping`
- `WholeClassFlippingEnglish.java: WholeClassFlippingEnglish`
- `WholeClassFlippingFrench.java: WholeClassFlippingFrench`
- `WholeClassFlippingTest.java: WholeClassFlippingTest`
- Direct public/protected methods include: hello1, hello2, hello1, hello2, testRUNEWARDClass, disable.

## Connections
- This folder belongs under `dragon-rider-rune-ward/src/test/java/org/dragonrider/runeward/test`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.runeward.Flip`.
- External imports visible in direct Java files include `org.junit.After`, `org.junit.Assert`, `org.junit.Test`, `org.junit.runner`, `org.springframework.beans`, `org.springframework.stereotype`, `org.springframework.test`.

## Conventions and gotchas
- JUnit tests mirror the production package structure; use existing test fixtures rather than duplicating setup.
