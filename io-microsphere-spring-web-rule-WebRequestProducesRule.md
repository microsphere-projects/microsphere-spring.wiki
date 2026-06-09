# WebRequestProducesRule

**Type:** `Class` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.rule` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/WebRequestProducesRule.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/WebRequestProducesRule.java)

## Overview

`NativeWebRequest WebRequest` Produces `WebRequestRule`



A logical disjunction (' || ') request condition to match a request's 'Accept' header
to a list of media type expressions. Two kinds of media type expressions are
supported, which are described in `RequestMapping#produces()` and
`RequestMapping#headers()` where the header name is 'Accept'.
Regardless of which syntax is used, the semantics are the same.

### Declaration

```java
public class WebRequestProducesRule extends AbstractWebRequestRule<ProduceMediaTypeExpression>
```

**Author:** Arjen Poutsma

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
    <artifactId>microsphere-spring-web</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.web.rule.WebRequestProducesRule;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `matches` |  |

## See Also

- `WebRequestRule`
- `org.springframework.web.servlet.mvc.condition.ProducesRequestCondition`
- `org.springframework.web.reactive.result.condition.ProducesRequestCondition`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
