# JoinAliasGenerator

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/JoinAliasGenerator.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/JoinAliasGenerator.java)

## Overview

A `ConfigurationBeanAliasGenerator` implementation that generates aliases by joining
the parts of the prefix with the bean name in a cohesive format.




For example, given a prefix like "user.config" and a bean name "dataSource", it would generate an alias like:
`userConfig + delimiter() + dataSource`, where the delimiter is defined by the implementing subclass.

### Declaration

```java
public abstract class JoinAliasGenerator implements ConfigurationBeanAliasGenerator
```

**Author:** qi.li

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.37-SNAPSHOT`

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
import io.microsphere.spring.beans.factory.support.JoinAliasGenerator;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `generateAlias` |  |

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
