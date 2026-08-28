# ViewUtils

**Type:** `Class` | **Module:** `microsphere-spring-webmvc` | **Package:** `io.microsphere.spring.webmvc.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-webmvc/src/main/java/io/microsphere/spring/webmvc/util/ViewUtils.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-webmvc/src/main/java/io/microsphere/spring/webmvc/util/ViewUtils.java)

## Overview

`View` Utilities class

### Declaration

```java
public abstract class ViewUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.39-SNAPSHOT`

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
    <artifactId>microsphere-spring-webmvc</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.webmvc.util.ViewUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getResponseStatus` | Get the `HttpStatusCode` for the `View` |
| `getSelectedContentType` | Get a Map with path variables. The map consists of String-based URI template variable names as keys and their |

### Method Details

#### `getResponseStatus`

```java
public static HttpStatusCode getResponseStatus(RequestAttributes requestAttributes)
```

Get the `HttpStatusCode` for the `View`

#### `getSelectedContentType`

```java
public static MediaType getSelectedContentType(RequestAttributes requestAttributes)
```

Get a Map with path variables. The map consists of String-based URI template variable names as keys and their
corresponding Object-based values -- extracted from segments of the URL and type converted.

## See Also

- `View`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
