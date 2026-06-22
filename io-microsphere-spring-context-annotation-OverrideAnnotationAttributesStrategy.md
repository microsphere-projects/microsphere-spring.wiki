# OverrideAnnotationAttributesStrategy

**Type:** `Interface` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.context.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/context/annotation/OverrideAnnotationAttributesStrategy.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/context/annotation/OverrideAnnotationAttributesStrategy.java)

## Overview

The strategy interface for overriding annotation attributes.



The instance of this interface is similar to the Spring bean, which will be
`BeanUtils#initializeBean(Object, ApplicationContext) initialized` and not
be registered as a Spring bean into the Spring `BeanFactory`.

### Declaration

```java
public interface OverrideAnnotationAttributesStrategy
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
import io.microsphere.spring.context.annotation.OverrideAnnotationAttributesStrategy;
```

## See Also

- `OverrideAnnotationAttributes`
- `BeanUtils#initializeBean(Object, ApplicationContext)`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
