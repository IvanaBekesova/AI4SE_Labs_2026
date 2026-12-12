# property

## Purpose
Property value types, typed bean types, and property collections.

## Key contents
- `BasePropertyBean.java: BasePropertyBean`
- `EstateScroll.java: EstateScroll`
- `package-info.java`
- `Property.java: Property`
- `PropertyBigDecimal.java: PropertyBigDecimal`
- `PropertyBigInteger.java: PropertyBigInteger`
- `PropertyBoolean.java: PropertyBoolean`
- `PropertyByte.java: PropertyByte`
- `PropertyCalendar.java: PropertyCalendar`
- `PropertyClass.java: PropertyClass`
- `PropertyDate.java: PropertyDate`
- `PropertyDouble.java: PropertyDouble`
- Direct public/protected methods include: getName, setName, getDescription, setDescription, getType, setType, getValue, setValue, getFixedValues, setFixedValues.

## Connections
- This folder belongs under `dragon-rider-core/src/main/java/org/dragonrider`.
- Direct child folders: `multi/`, `store/`, `util/`.
- Internal package dependencies visible in direct Java files: `org.dragonrider.exception.InvalidPropertyTypeException`, `org.dragonrider.property.PropertyLogLevel`, `org.dragonrider.property.util`, `org.dragonrider.utils.Util`.
- External imports visible in direct Java files include `java.io.Serializable`, `java.lang.reflect`, `java.math.BigDecimal`, `java.math.BigInteger`, `java.text.ParseException`, `java.text.SimpleDateFormat`, `java.time.Instant`, `java.time.LocalDateTime`.

## Conventions and gotchas
- Production code under `src/main`; avoid putting test-only classes here.
- Interfaces and abstract/base implementations define contracts used by backend-specific modules.
- Match the surrounding package conventions and keep changes narrow; no build/generated output belongs here.
