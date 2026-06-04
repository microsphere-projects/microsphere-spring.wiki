# MediaTypeExpression

**Type:** `Interface` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.rule` | **Since:** `3.1`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/MediaTypeExpression.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/MediaTypeExpression.java)

## Overview

A contract for media type expressions (e.g. "text/plain", "!text/plain") as
defined in the `@RequestMapping` annotation for "consumes" and
"produces" conditions.

### Declaration

```java
public interface MediaTypeExpression
```

**Author:** Rossen Stoyanchev

## Version Information

- **Introduced in:** `3.1`
- **Current Project Version:** `0.2.22-SNAPSHOT`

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
import io.microsphere.spring.web.rule.MediaTypeExpression;
```

## See Also

- `RequestMapping#consumes()`
- `RequestMapping#produces()`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
