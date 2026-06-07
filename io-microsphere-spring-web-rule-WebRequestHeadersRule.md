# WebRequestHeadersRule

**Type:** `Class` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.rule` | **Since:** `1.0.066`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/WebRequestHeadersRule.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/WebRequestHeadersRule.java)

## Overview

`NativeWebRequest WebRequest` Headers `WebRequestRule`



A logical conjunction (`' && '`) request condition that matches a request against
a set of header expressions with syntax defined in `RequestMapping#headers()`.



Expressions passed to the constructor with header names 'Accept' or
'Content-Type' are ignored.

### Declaration

```java
public class WebRequestHeadersRule extends AbstractWebRequestRule<WebRequestHeaderExpression>
```

**Author:** Arjen Poutsma

## Version Information

- **Introduced in:** `1.0.066`
- **Current Project Version:** `0.2.24-SNAPSHOT`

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
import io.microsphere.spring.web.rule.WebRequestHeadersRule;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `matches` |  |

## See Also

- `WebRequestRule`
- `org.springframework.web.servlet.mvc.condition.HeadersRequestCondition`
- `org.springframework.web.reactive.result.condition.HeadersRequestCondition`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
