# SpringEnvironmentURLConnectionFactory

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.net` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/net/SpringEnvironmentURLConnectionFactory.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/net/SpringEnvironmentURLConnectionFactory.java)

## Overview

Spring `Environment` `SubProtocolURLConnectionFactory`



The URL pattern : "spring:env:{type}://...",

    - {type} : the source type(optional), `#PROPERTY_SOURCES_TYPE "property-sources"`(as default when type is absent)
    or `#PROFILES_TYPE "profiles"`

### Declaration

```java
public class SpringEnvironmentURLConnectionFactory extends SpringSubProtocolURLConnectionFactory
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.31-SNAPSHOT`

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
import io.microsphere.spring.net.SpringEnvironmentURLConnectionFactory;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `create` |  |

## See Also

- `Environment`
- `SubProtocolURLConnectionFactory`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
