# web

## Purpose
Web API configuration and provider/building support.

## Key contents
- `DragonRiderDispatcherServlet.java: DragonRiderDispatcherServlet`
- `DragonRiderServlet.java: DragonRiderServlet`
- `package-info.java`
- Direct public/protected methods include: doGet, doPost, init, getDragonRider, setDragonRider.

## Connections
- This folder belongs under `dragon-rider-web/src/main/java/org/dragonrider`.
- Direct child folders: `bean/`, `console/`, `controller/`, `embedded/`, `taglib/`, `thymeleaf/`, `utils/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.DragonRider`, `org.dragonrider.web.bean`, `org.dragonrider.web.controller`, `org.dragonrider.web.thymeleaf`.
- External imports visible in direct Java files include `java.io.IOException`, `java.lang.reflect`, `java.util.HashMap`, `java.util.Map`, `javax.servlet.ServletConfig`, `javax.servlet.ServletException`, `javax.servlet.http`, `org.slf4j.Logger`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
