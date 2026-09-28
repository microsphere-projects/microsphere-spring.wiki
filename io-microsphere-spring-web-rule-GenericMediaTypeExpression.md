# GenericMediaTypeExpression

**Type:** `Class` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.rule` | **Since:** `3.1`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/GenericMediaTypeExpression.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/rule/GenericMediaTypeExpression.java)

## Overview

A `MediaTypeExpression` implementation that supports matching
against a specific media type, with optional negation.



This class is used to represent media type expressions as described
in Spring's `RequestMapping` annotations, such as those used in
`RequestMapping#consumes()` and `RequestMapping#produces()`.



Examples of media type expressions include:

    - `"application/json"` - Matches JSON content.
    - `"!text/plain"` - Matches anything *except* plain text.
    - `"application/*+xml"` - Matches XML-based content types such as
        `"application/xml"` or `"application/atom+xml"`.




Instances of this class are immutable and can be safely shared.

### Declaration

```java
public class GenericMediaTypeExpression implements MediaTypeExpression, Comparable<GenericMediaTypeExpression>
```

**Author:** Arjen Poutsma

## Version Information

- **Introduced in:** `3.1`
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
import io.microsphere.spring.web.rule.GenericMediaTypeExpression;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getMediaType` |  |
| `isNegated` |  |
| `compareTo` |  |
| `of` |  |

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
