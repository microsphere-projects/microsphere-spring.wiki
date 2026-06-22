# ListenableConfigurableEnvironment

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.core.env` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/core/env/ListenableConfigurableEnvironment.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/core/env/ListenableConfigurableEnvironment.java)

## Overview

`ConfigurableEnvironment` with intercepting features

### Declaration

```java
public class ListenableConfigurableEnvironment implements ConfigurableEnvironment
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.28-SNAPSHOT`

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
import io.microsphere.spring.core.env.ListenableConfigurableEnvironment;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `matchesProfiles` | The prefix of the property name of `ListenableConfigurableEnvironment` |
| `acceptsProfiles` |  |
| `acceptsProfiles` | {@inheritDoc} |
| `containsProperty` |  |
| `getProperty` |  |
| `getProperty` |  |
| `getProperty` |  |
| `getProperty` |  |
| `getRequiredProperty` |  |
| `getRequiredProperty` |  |
| `resolvePlaceholders` |  |
| `resolveRequiredPlaceholders` |  |
| `getConversionService` |  |
| `setConversionService` |  |
| `setPlaceholderPrefix` |  |
| `setPlaceholderSuffix` |  |
| `setValueSeparator` |  |
| `setEscapeCharacter` | {@inheritDoc} |
| `setIgnoreUnresolvableNestedPlaceholders` |  |
| `setRequiredProperties` |  |

### Method Details

#### `matchesProfiles`

```java
public boolean matchesProfiles(String... profileExpressions)
```

The prefix of the property name of `ListenableConfigurableEnvironment`
/
public static final String PROPERTY_NAME_PREFIX = MICROSPHERE_SPRING_PROPERTY_NAME_PREFIX + "listenable-environment.";

private static final String DEFAULT_ENABLED = "false";

/**
The property name of `ListenableConfigurableEnvironment` to be 'enabled'
/

*Since: Spring Framework 5.3.28*

## See Also

- `ListenableConfigurableEnvironmentInitializer`
- `EnvironmentListener`
- `ProfileListener`
- `PropertyResolverListener`
- `ConfigurableEnvironment`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
