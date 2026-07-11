# TestFilterRegistration

**Type:** `Class` | **Module:** `microsphere-spring-test` | **Package:** `io.microsphere.spring.test.web.servlet` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-test/src/main/java/io/microsphere/spring/test/web/servlet/TestFilterRegistration.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-test/src/main/java/io/microsphere/spring/test/web/servlet/TestFilterRegistration.java)

## Overview

Test `FilterRegistration.Dynamic`

### Declaration

```java
public class TestFilterRegistration implements FilterRegistration.Dynamic
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.36-SNAPSHOT`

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
    <artifactId>microsphere-spring-test</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.test.web.servlet.TestFilterRegistration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `setAsyncSupported` |  |
| `getName` |  |
| `getClassName` |  |
| `setInitParameter` |  |
| `getInitParameter` |  |
| `setInitParameters` |  |
| `addMappingForServletNames` |  |
| `getServletNameMappings` |  |
| `addMappingForUrlPatterns` |  |
| `getUrlPatternMappings` |  |
| `getFilter` | Get the Filter |
| `isAsyncSupported` | Get the Async Supported |

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
