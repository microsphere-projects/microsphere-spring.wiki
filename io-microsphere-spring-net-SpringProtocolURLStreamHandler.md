# SpringProtocolURLStreamHandler

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.net` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/net/SpringProtocolURLStreamHandler.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/net/SpringProtocolURLStreamHandler.java)

## Overview

The Spring `URLStreamHandler` component supports supports the "spring" sub-protocols,
like "spring:{sub-protocol}:{ext-1}: ... :{ext-n}://...",
{sub-protocol} is required, each between {ext-1} to {ext-n} is the optional extension part.
for instance, "spring:resource:classpath://abc.properties",

    - {sub-protocol} : "resource"
    - {ext-1} : "classpath"

### Declaration

```java
public class SpringProtocolURLStreamHandler extends ExtendableProtocolURLStreamHandler implements InitializingBean, ResourceLoaderAware, BeanFactoryAware, EnvironmentAware
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.39-SNAPSHOT`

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
import io.microsphere.spring.net.SpringProtocolURLStreamHandler;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `afterPropertiesSet` |  |
| `openConnection` |  |
| `getResourceLoader` |  |
| `setResourceLoader` |  |
| `setBeanFactory` |  |
| `setEnvironment` |  |

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
