# DefaultPropertiesPropertySources

**Type:** `Annotation` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.config.context.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/config/context/annotation/DefaultPropertiesPropertySources.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/config/context/annotation/DefaultPropertiesPropertySources.java)

## Overview

A container annotation that holds multiple `DefaultPropertiesPropertySource @DefaultPropertiesPropertySource` annotations.



This annotation is used to declare multiple `DefaultPropertiesPropertySource` on a configuration class,
allowing the configuration of multiple property sources with default properties in a Spring application context.


### Examples Usage
#### Basic Usage
<pre>{@code

### Declaration

```java
public @interface DefaultPropertiesPropertySources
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
@DefaultPropertiesPropertySources(value = {
    @DefaultPropertiesPropertySource(name = "default1", properties = {"key1=value1", "key2=value2"}),
    @DefaultPropertiesPropertySource(name = "default2", properties = {"key3=value3", "key4=value4"})
})
public class MyConfig {
}
```

### Example 2

```java
@DefaultPropertiesPropertySource(name = "default1", properties = {"key1=value1", "key2=value2"})
@DefaultPropertiesPropertySource(name = "default2", properties = {"key3=value3", "key4=value4"})
public class MyConfig {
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
import io.microsphere.spring.config.context.annotation.DefaultPropertiesPropertySources;
```

## See Also

- `DefaultPropertiesPropertySource`
- `DefaultPropertiesPropertySourcesLoader`
- `org.springframework.core.env.PropertySource`
- `Configuration`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
