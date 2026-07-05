# MimeTypeUtils

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/util/MimeTypeUtils.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/util/MimeTypeUtils.java)

## Overview

The utility class for MIME Type

### Declaration

```java
public abstract class MimeTypeUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.34-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-context</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.util.MimeTypeUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isPresentIn` | Public constant mime type for `application/graphql+json`. |
| `equalsTypeAndSubtype` | Similar to `MimeType#equals(Object)` but based on the type and subtype |
| `getSubtypeSuffix` | Return the subtype suffix as defined in RFC 6839. |
| `compare` |  |

### Method Details

#### `isPresentIn`

```java
public static boolean isPresentIn(MimeType targetMimeType, Collection<? extends MimeType> mimeTypes)
```

Public constant mime type for `application/graphql+json`.

*Since: Spring Framework 5.3.19*

#### `equalsTypeAndSubtype`

```java
public static boolean equalsTypeAndSubtype(MimeType one, MimeType other)
```

Similar to `MimeType#equals(Object)` but based on the type and subtype
only, i.e. ignoring parameters.

*Since: Spring Framework 5.1.4*

## See Also

- `MimeType`
- `org.springframework.util.MimeTypeUtils`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
