# EnvironmentUtils

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.core.env` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/core/env/EnvironmentUtils.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/core/env/EnvironmentUtils.java)

## Overview

`Environment` Utilities class

### Declaration

```java
public abstract class EnvironmentUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.23-SNAPSHOT`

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
import io.microsphere.spring.core.env.EnvironmentUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `asConfigurableEnvironment` | Cast `Environment` to `ConfigurableEnvironment` |
| `getConversionService` | Get the properties from the specified `Environment` and property names |
| `resolveCommaDelimitedValueToList` | Resolve the comma delimited value to `List` |
| `resolvePlaceholders` | Resolve the placeholders |
| `resolvePlaceholders` | Resolve the placeholders |

### Method Details

#### `asConfigurableEnvironment`

```java
public static ConfigurableEnvironment asConfigurableEnvironment(Environment environment)
```

Cast `Environment` to `ConfigurableEnvironment`

#### `getConversionService`

```java
public static ConversionService getConversionService(Environment environment)
```

Get the properties from the specified `Environment` and property names

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
