# JsonPropertySource

**Type:** `Annotation` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.config.env.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/config/env/annotation/JsonPropertySource.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/config/env/annotation/JsonPropertySource.java)

## Overview

The extension annotation of `ResourcePropertySource @ResourcePropertySource` providing a convenient and declarative
mechanism for adding a JSON `PropertySource` to Spring's Environment.
To be used in conjunction with `Configuration @Configuration` classes.



Using `JsonPropertySource` allows declarative loading of external JSON configuration files into the Spring
application context's environment. It supports both single and wildcard resource locations, with optional sorting and
encoding configurations.

### Example Usage
#### Example 1: Basic usage
<pre>
{@code

### Declaration

```java
public @interface JsonPropertySource
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.32-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Example 1

```java
@JsonPropertySource(value = "classpath:/app.json", first = true)
@Configuration
public class AppConfig {
    // configuration beans
}
```

### Example 2

```java
@JsonPropertySource(value = "classpath:/app.json", encoding = "ISO-8859-1")
@Configuration
public class AppConfig {
    // configuration beans
}
```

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
import io.microsphere.spring.config.env.annotation.JsonPropertySource;
```

## See Also

- `ResourcePropertySource`
- `JsonPropertySourceFactory`
- `MapPropertySource`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
