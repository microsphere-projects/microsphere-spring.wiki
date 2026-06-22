# ConversionServiceResolver

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.core.convert.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/core/convert/support/ConversionServiceResolver.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/core/convert/support/ConversionServiceResolver.java)

## Overview

The class to resolve a singleton instance of `ConversionService` that may be retrieved from Spring
`ConfigurableApplicationContext#CONVERSION_SERVICE_BEAN_NAME built-in bean` or create a new one.

### Declaration

```java
public class ConversionServiceResolver
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.29-SNAPSHOT`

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
import io.microsphere.spring.core.convert.support.ConversionServiceResolver;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `resolve` |  |
| `resolve` |  |

## See Also

- `ConversionService`
- `ConfigurableApplicationContext#CONVERSION_SERVICE_BEAN_NAME`
- `SingletonBeanRegistry#registerSingleton(String, Object)`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
