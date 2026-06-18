# ResourceUtils

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.core.io` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/core/io/ResourceUtils.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/core/io/ResourceUtils.java)

## Overview

The utilities class for `Resource`

### Declaration

```java
public abstract class ResourceUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.26-SNAPSHOT`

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
import io.microsphere.spring.core.io.ResourceUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `isFileUrlResource` | Determine whether the specified `Resource` is a `org.springframework.core.io.FileUrlResource` |
| `isFileBasedResource` | Determine whether the specified `Resource` is a file based `Resource` |

### Method Details

#### `isFileUrlResource`

```java
public static boolean isFileUrlResource(Resource resource)
```

Determine whether the specified `Resource` is a `org.springframework.core.io.FileUrlResource`

#### `isFileBasedResource`

```java
public static boolean isFileBasedResource(Resource resource)
```

Determine whether the specified `Resource` is a file based `Resource`

## See Also

- `Resource`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
