# ConfigurableApplicationContextInitializer

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.context` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/context/ConfigurableApplicationContextInitializer.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/context/ConfigurableApplicationContextInitializer.java)

## Overview

An abstract base class for `ApplicationContextInitializer` implementations targeting `ConfigurableApplicationContext`.
It provides built-in support for enabling or disabling the initializer via configuration properties,
as well as automatic self-registration into the Spring context.

### Example Usage
<pre>{@code
public class MyCustomInitializer extends ConfigurableApplicationContextInitializer {

### Declaration

```java
public abstract class ConfigurableApplicationContextInitializer implements
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.39-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
public class MyCustomInitializer extends ConfigurableApplicationContextInitializer {

    @Override
    protected void initialize(ConfigurableApplicationContext context, ConfigurableEnvironment environment) {
        // Perform custom initialization logic here
    }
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
import io.microsphere.spring.context.ConfigurableApplicationContextInitializer;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `initialize` |  |
| `getEnabledPropertyName` | Initialize the `ConfigurableApplicationContext`. |
| `getDefaultEnabled` | Get the default value of enabled |

### Method Details

#### `getEnabledPropertyName`

```java
public String getEnabledPropertyName()
```

Initialize the `ConfigurableApplicationContext`.

## See Also

- `ApplicationContextInitializer`
- `ConfigurableApplicationContext`
- `ConfigurableEnvironment`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
