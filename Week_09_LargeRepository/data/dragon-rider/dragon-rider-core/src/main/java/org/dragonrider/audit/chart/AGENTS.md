# chart

## Purpose
Source-package directory containing Java classes related to its package name.

## Key contents
- `AbstractChart.java: AbstractChart`
- `BarChart.java: BarChart`
- `package-info.java`
- `PieChart.java: PieChart`
- `Serie.java: Serie`
- `TimeSeriesChart.java: TimeSeriesChart`
- Direct public/protected methods include: getTitle, setTitle, toString, toJson, getChartBars, toJson, toString, getSectors, toString, getLabel.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider/audit`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.audit.Event`, `org.dragonrider.audit.MutableHitCount`, `org.dragonrider.utils.JsonUtils`.
- External imports visible in direct Java files include `java.io.Serializable`, `java.text.SimpleDateFormat`, `java.util.ArrayList`, `java.util.Date`, `java.util.HashMap`, `java.util.List`, `java.util.Map`, `java.util.concurrent`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
