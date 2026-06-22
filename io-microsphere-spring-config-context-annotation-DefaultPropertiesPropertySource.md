# DefaultPropertiesPropertySource

**Type:** `Annotation` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.config.context.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/config/context/annotation/DefaultPropertiesPropertySource.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/config/context/annotation/DefaultPropertiesPropertySource.java)

## Overview

A variant of the `PropertySource @PropertySource` annotation for the `org.springframework.core.env.PropertySource PropertySource`
named `PropertySourcesUtils#DEFAULT_PROPERTIES_PROPERTY_SOURCE_NAME "defaultProperties"`.




Annotation providing a convenient and declarative mechanism for adding a
`org.springframework.core.env.PropertySource PropertySource` to Spring's Environment.
To be used in conjunction with `Configuration @Configuration` classes.

### Example Usage
<pre>
{@code

### Declaration

```java
public @interface DefaultPropertiesPropertySource
```

**Author:** Mercy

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
    <artifactId>microsphere-spring-context</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.config.context.annotation.DefaultPropertiesPropertySource;
```

## See Also

- `PropertySource`
- `PropertySourcesUtils#DEFAULT_PROPERTIES_PROPERTY_SOURCE_NAME`
- `ResourcePropertySource`
- `org.springframework.core.env.PropertySource`
- `Configuration`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
