# PropertiesUtils

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.core.io.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/core/io/support/PropertiesUtils.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/core/io/support/PropertiesUtils.java)

## Overview

The utility class for `Properties`

### Declaration

```java
public abstract class PropertiesUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.25-SNAPSHOT`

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
import io.microsphere.spring.core.io.support.PropertiesUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `loadProperties` | Load `Properties` from the specified `propertiesValue` |
| `loadProperties` | Load `Properties` from the specified `propertiesValue` |

### Method Details

#### `loadProperties`

```java
public static Properties loadProperties(String... propertiesValue)
```

Load `Properties` from the specified `propertiesValue`

#### `loadProperties`

```java
public static Properties loadProperties(String[] propertiesValue, @Nullable PropertyResolver propertyResolver)
```

Load `Properties` from the specified `propertiesValue`

## See Also

- `Properties`
- `Utils`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
