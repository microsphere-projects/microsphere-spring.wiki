# WebType

**Type:** `Enum` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/util/WebType.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/util/WebType.java)

## Overview

The enumeration of Web Type

### Declaration

```java
public enum WebType
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.37-SNAPSHOT`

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
    <artifactId>microsphere-spring-web</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.web.util.WebType;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `valueOf` | The servlet-based web |

### Method Details

#### `valueOf`

```java
public static WebType valueOf(NativeWebRequest request)
```

The servlet-based web
/
SERVLET,

/**
The reactive web
/
REACTIVE,

/**
The non-web
/
NONE;

/**
Resolve the `WebType` from the given `NativeWebRequest`.

## See Also

- `NativeWebRequest`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
