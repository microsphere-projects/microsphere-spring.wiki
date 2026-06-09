# P6DataSourceBeanDefinitionRegistrar

**Type:** `Class` | **Module:** `microsphere-spring-jdbc` | **Package:** `io.microsphere.spring.jdbc.p6spy.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-jdbc/src/main/java/io/microsphere/spring/jdbc/p6spy/annotation/P6DataSourceBeanDefinitionRegistrar.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-jdbc/src/main/java/io/microsphere/spring/jdbc/p6spy/annotation/P6DataSourceBeanDefinitionRegistrar.java)

## Overview

The `ImportBeanDefinitionRegistrar` class to register `BeanDefinition BeanDefinitions`

### Declaration

```java
class P6DataSourceBeanDefinitionRegistrar implements ImportBeanDefinitionRegistrar, BeanFactoryAware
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
    <artifactId>microsphere-spring-jdbc</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.jdbc.p6spy.annotation.P6DataSourceBeanDefinitionRegistrar;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `registerBeanDefinitions` |  |
| `setBeanFactory` |  |

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
