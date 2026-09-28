# PropertyResolverListener

**Type:** `Interface` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.core.env` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/core/env/PropertyResolverListener.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/core/env/PropertyResolverListener.java)

## Overview

The interface listens the manipulation of `ConfigurablePropertyResolver PropertyResolvers'` profiles including:


    - `PropertyResolver#getProperty(String, String)`
    - `PropertyResolver#getProperty(String, Class, Object)`
    - `PropertyResolver#getRequiredProperty(String, Class)`
    - `PropertyResolver#resolvePlaceholders(String)`
    - `PropertyResolver#resolveRequiredPlaceholders(String)`
    - `ConfigurablePropertyResolver#setRequiredProperties(String...)`
    - `ConfigurablePropertyResolver#validateRequiredProperties()`
    - `ConfigurablePropertyResolver#setConversionService(ConfigurableConversionService)`
    - `ConfigurablePropertyResolver#setPlaceholderPrefix(String)`
    - `ConfigurablePropertyResolver#setPlaceholderSuffix(String)`
    - `ConfigurablePropertyResolver#setIgnoreUnresolvableNestedPlaceholders(boolean)`
    - `ConfigurablePropertyResolver#setValueSeparator(String)`

### Declaration

```java
public interface PropertyResolverListener
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.40-SNAPSHOT`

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
import io.microsphere.spring.core.env.PropertyResolverListener;
```

## See Also

- `ConfigurablePropertyResolver`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
