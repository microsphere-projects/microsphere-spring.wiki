# TestConditionContext

**Type:** `Class` | **Module:** `microsphere-spring-test` | **Package:** `io.microsphere.spring.test.context.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-test/src/main/java/io/microsphere/spring/test/context/annotation/TestConditionContext.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-test/src/main/java/io/microsphere/spring/test/context/annotation/TestConditionContext.java)

## Overview

`ConditionContext` for testing

### Declaration

```java
public class TestConditionContext implements ConditionContext, ApplicationContextAware
```

**Author:** Mercy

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
    <artifactId>microsphere-spring-test</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.test.context.annotation.TestConditionContext;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getRegistry` |  |
| `getBeanFactory` |  |
| `getEnvironment` |  |
| `getResourceLoader` |  |
| `getClassLoader` |  |
| `setApplicationContext` |  |

## See Also

- `ConditionContext`
- `Conditional`
- `Condition`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
