# PropertyResolverUtils

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.core.env` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/core/env/PropertyResolverUtils.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/core/env/PropertyResolverUtils.java)

## Overview

The utilties class for `PropertyResolver`

### Declaration

```java
public abstract class PropertyResolverUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.22-SNAPSHOT`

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
import io.microsphere.spring.core.env.PropertyResolverUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `resolvePlaceholders` | Resolve the placeholders in the source `Map` |
| `resolvePlaceholders` | Resolve the placeholders in the source `String` array |
| `resolvePlaceholders` | Resolve the placeholders in the source `String` |

### Method Details

#### `resolvePlaceholders`

```java
public static String[] resolvePlaceholders(@Nullable String[] values, @Nullable PropertyResolver propertyResolver)
```

Resolve the placeholders in the source `String` array

#### `resolvePlaceholders`

```java
public static String resolvePlaceholders(@Nullable String attributeValue, @Nullable PropertyResolver propertyResolver)
```

Resolve the placeholders in the source `String`

## See Also

- `PropertyResolver`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
