# JsonPropertySourceFactory

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.config.env.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/config/env/support/JsonPropertySourceFactory.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/config/env/support/JsonPropertySourceFactory.java)

## Overview

`PropertySourceFactory` implementation that creates `PropertySource` instances from JSON resources.



This class reads JSON content and converts it into a `MapPropertySource`, allowing the properties defined in the
JSON resource to be easily integrated into the Spring environment.


### Example Usage
Suppose you have a JSON resource with the following content:
<pre>`{
    "app": {
        "name": "My Application",
        "version": "1.0.0"
    `
}
}</pre>



You can use this factory to load the JSON file as a property source:
<pre>`EncodedResource encodedResource = new EncodedResource(resource);
PropertySource propertySource = jsonPropertySourceFactory.createPropertySource("jsonProperties", encodedResource);
environment.getPropertySources().addLast(propertySource);
`</pre>



After adding the property source to the environment, you can access properties like:

    - `environment.getProperty("app.name")` which returns "My Application"
    - `environment.getProperty("app.version")` which returns "1.0.0"

### Declaration

```java
public class JsonPropertySourceFactory implements PropertySourceFactory
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.27-SNAPSHOT`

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
{
    "app": {
        "name": "My Application",
        "version": "1.0.0"
    }
}
```

### Example 2

```java
EncodedResource encodedResource = new EncodedResource(resource);
PropertySource propertySource = jsonPropertySourceFactory.createPropertySource("jsonProperties", encodedResource);
environment.getPropertySources().addLast(propertySource);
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
import io.microsphere.spring.config.env.support.JsonPropertySourceFactory;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `createPropertySource` |  |

## See Also

- `JsonPropertySource`
- `PropertySourceFactory`
- `PropertySource`
- `MapPropertySource`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
