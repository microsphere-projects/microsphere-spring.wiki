# YamlPropertySourceFactory

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.config.env.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/config/env/support/YamlPropertySourceFactory.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/config/env/support/YamlPropertySourceFactory.java)

## Overview

A `PropertySourceFactory` implementation that creates `PropertySource` instances from YAML resources.



This factory processes YAML files into a `java.util.Map` using `ResourceYamlProcessor`,
and wraps the result in an `ImmutableMapPropertySource` to ensure immutability.

### Example Usage
<pre>`// Configure a Spring Environment to use this factory for loading YAML resources
ConfigurableEnvironment environment = context.getEnvironment();
environment.setPropertySources(new YamlPropertySourceFactory().createPropertySource("my-config", encodedResource));
`</pre>



For more information on how YAML resources are processed, see `ResourceYamlProcessor`.

### Declaration

```java
public class YamlPropertySourceFactory implements PropertySourceFactory
```

**Author:** Mercy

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

## Examples

```java
// Configure a Spring Environment to use this factory for loading YAML resources
ConfigurableEnvironment environment = context.getEnvironment();
environment.setPropertySources(new YamlPropertySourceFactory().createPropertySource("my-config", encodedResource));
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
import io.microsphere.spring.config.env.support.YamlPropertySourceFactory;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `createPropertySource` |  |

## See Also

- `YamlPropertySource`
- `PropertySourceFactory`
- `PropertySource`
- `ResourceYamlProcessor`
- `ImmutableMapPropertySource`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
