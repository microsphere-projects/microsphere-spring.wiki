# DefaultConfigurationBeanAliasGenerator

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/DefaultConfigurationBeanAliasGenerator.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/DefaultConfigurationBeanAliasGenerator.java)

## Overview

A `ConfigurationBeanAliasGenerator` implementation that generates configuration bean aliases
by combining the simple name of the configuration class and the capitalized bean name.




For example, if the configuration class is `com.example.config.AppConfig` and the bean name is
`dataSource`, the generated alias will be: `AppConfigDataSource`.

### Declaration

```java
public class DefaultConfigurationBeanAliasGenerator implements ConfigurationBeanAliasGenerator
```

**Author:** qi.li

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.27-SNAPSHOT`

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
import io.microsphere.spring.beans.factory.support.DefaultConfigurationBeanAliasGenerator;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `generateAlias` |  |

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
