# WebRequestParamsRule

**Type:** `Class` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.rule` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/WebRequestParamsRule.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/WebRequestParamsRule.java)

## Overview

A `WebRequestRule` that matches requests based on parameter expressions.



This class extends `AbstractWebRequestRule` with support for
`WebRequestParamExpression` to define conditions on request parameters.

### Example Usage
<pre>`// Create a rule that matches requests with the parameter "foo" set to "bar"
WebRequestParamsRule rule = new WebRequestParamsRule("foo=bar");

// Create a rule that matches requests with both "foo=bar" and "baz"
WebRequestParamsRule rule = new WebRequestParamsRule("foo=bar", "baz");
`</pre>

### Declaration

```java
public class WebRequestParamsRule extends AbstractWebRequestRule<WebRequestParamExpression>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.21-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Create a rule that matches requests with the parameter "foo" set to "bar"
WebRequestParamsRule rule = new WebRequestParamsRule("foo=bar");

// Create a rule that matches requests with both "foo=bar" and "baz"
WebRequestParamsRule rule = new WebRequestParamsRule("foo=bar", "baz");
```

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
import io.microsphere.spring.web.rule.WebRequestParamsRule;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `matches` |  |

## See Also

- `WebRequestParamExpression`
- `AbstractWebRequestRule`
- `org.springframework.web.servlet.mvc.condition.ParamsRequestCondition`
- `org.springframework.web.reactive.result.condition.ParamsRequestCondition`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
