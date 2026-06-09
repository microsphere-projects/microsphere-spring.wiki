# PropertyValuesUtils

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/PropertyValuesUtils.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/PropertyValuesUtils.java)

## Overview

`PropertyValues` Utilities

### Declaration

```java
public abstract class PropertyValuesUtils implements Utils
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

## Examples

### Method Examples

#### `getSubPropertyValues`

```java
ConfigurableEnvironment environment = context.getEnvironment();
PropertyValues databaseProperties = PropertyValuesUtils.getSubPropertyValues(environment, "database.");
// This will include all properties under "database.*"
```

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
import io.microsphere.spring.beans.PropertyValuesUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getSubPropertyValues` | Extracts a subset of properties from the given `ConfigurableEnvironment` based on the specified prefix, |

### Method Details

#### `getSubPropertyValues`

```java
public static PropertyValues getSubPropertyValues(ConfigurableEnvironment environment, String prefix)
```

Extracts a subset of properties from the given `ConfigurableEnvironment` based on the specified prefix,
and returns them as a `PropertyValues` instance.



This method is useful when you need to isolate a group of related properties, such as those
belonging to a specific configuration section.

### Example Usage
<pre>
ConfigurableEnvironment environment = context.getEnvironment();
PropertyValues databaseProperties = PropertyValuesUtils.getSubPropertyValues(environment, "database.");
// This will include all properties under "database.*"
</pre>

## See Also

- `PropertyValues`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
