# ConsumeMediaTypeExpression

**Type:** `Class` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.rule` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/ConsumeMediaTypeExpression.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/ConsumeMediaTypeExpression.java)

## Overview

Parses and matches a single media type expression to a request's 'Content-Type' header.

### Declaration

```java
public class ConsumeMediaTypeExpression extends GenericMediaTypeExpression
```

**Author:** Arjen Poutsma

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
    <artifactId>microsphere-spring-web</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.web.rule.ConsumeMediaTypeExpression;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `match` |  |
| `parseExpressions` |  |

## See Also

- `org.springframework.web.servlet.mvc.condition.ConsumesRequestCondition.ConsumeMediaTypeExpression`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
