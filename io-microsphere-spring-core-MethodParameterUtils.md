# MethodParameterUtils

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.core` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/core/MethodParameterUtils.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/core/MethodParameterUtils.java)

## Overview

The utility class for `MethodParameter`

### Declaration

```java
public abstract class MethodParameterUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.21-SNAPSHOT`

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
import io.microsphere.spring.core.MethodParameterUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `forParameter` | Create a new MethodParameter for the given parameter descriptor. |
| `forExecutable` | Create a new MethodParameter for the given method or constructor. |

### Method Details

#### `forParameter`

```java
public static MethodParameter forParameter(Parameter parameter)
```

Create a new MethodParameter for the given parameter descriptor.


This is a convenience factory method for scenarios where a
Java 8 `Parameter` descriptor is already available.

*Since: Spring Framework 5.0*

#### `forExecutable`

```java
public static MethodParameter forExecutable(Executable executable, int parameterIndex)
```

Create a new MethodParameter for the given method or constructor.


This is a convenience factory method for scenarios where a
Method or Constructor reference is treated in a generic fashion.

*Since: Spring Framework 5.0*

## See Also

- `MethodParameter`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
