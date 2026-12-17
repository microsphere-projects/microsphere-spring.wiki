# WebRequestPatternsRule

**Type:** `Class` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.rule` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/WebRequestPatternsRule.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/WebRequestPatternsRule.java)

## Overview

`NativeWebRequest WebRequest` Patterns `WebRequestRule`



A logical disjunction (' || ') request condition that matches a request
against a set of URL path patterns.



In contrast to `org.springframework.web.servlet.mvc.condition.PathPatternsRequestCondition PathPatternsRequestCondition`
which uses parsed `PathPattern`s, this condition does String pattern matching via
`org.springframework.util.AntPathMatcher AntPathMatcher`.

### Declaration

```java
public class WebRequestPatternsRule extends AbstractWebRequestRule<String>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.40-SNAPSHOT`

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
import io.microsphere.spring.web.rule.WebRequestPatternsRule;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `matches` |  |
| `matches` |  |
| `getMatchingPatterns` |  |

## See Also

- `org.springframework.web.servlet.mvc.condition.PatternsRequestCondition`
- `org.springframework.web.reactive.result.condition.PatternsRequestCondition`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
