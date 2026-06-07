# WebUtils

**Type:** `Class` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/util/WebUtils.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/util/WebUtils.java)

## Overview

The utilties class for Spring Web

### Declaration

```java
public abstract class WebUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.24-SNAPSHOT`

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
import io.microsphere.spring.web.util.WebUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isHandlerMethod` | Determine whether the specified handler is `HandlerMethod` |
| `isNoArgumentHandlerMethod` | Determine whether the specified handler is `HandlerMethod` and no argument |
| `isNoArgumentHandlerMethod` | Determine whether the specified `HandlerMethod` is no argument |
| `resolveHandlerMethod` | Resolve the `HandlerMethod` from the specified handler |

### Method Details

#### `isHandlerMethod`

```java
public static boolean isHandlerMethod(@Nullable Object handler)
```

Determine whether the specified handler is `HandlerMethod`

#### `isNoArgumentHandlerMethod`

```java
public static boolean isNoArgumentHandlerMethod(@Nullable Object handler)
```

Determine whether the specified handler is `HandlerMethod` and no argument

#### `isNoArgumentHandlerMethod`

```java
public static boolean isNoArgumentHandlerMethod(@Nullable HandlerMethod handlerMethod)
```

Determine whether the specified `HandlerMethod` is no argument

#### `resolveHandlerMethod`

```java
public static HandlerMethod resolveHandlerMethod(Object handler)
```

Resolve the `HandlerMethod` from the specified handler

## See Also

- `HandlerMethod`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
