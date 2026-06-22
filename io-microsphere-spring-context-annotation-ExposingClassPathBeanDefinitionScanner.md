# ExposingClassPathBeanDefinitionScanner

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.context.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/context/annotation/ExposingClassPathBeanDefinitionScanner.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/context/annotation/ExposingClassPathBeanDefinitionScanner.java)

## Overview

A extension class of `ClassPathBeanDefinitionScanner` to expose some methods:

    - `ClassPathBeanDefinitionScanner#doScan(String...)`
    - `ClassPathBeanDefinitionScanner#checkCandidate(String, BeanDefinition)`




`ExposingClassPathBeanDefinitionScanner` also supports the features from `#getRegistry() BeanDefinitionRegistry`
and `#getSingletonBeanRegistry() SingletonBeanRegistry`

### Example Usage
<pre>`// Create an instance with a BeanDefinitionRegistry
    ExposingClassPathBeanDefinitionScanner scanner = new ExposingClassPathBeanDefinitionScanner(registry, useDefaultFilters, environment, resourceLoader);

    // Perform a scan to detect and register beans
    Set beanDefinitions = scanner.doScan("com.example.package");

    // Register a custom bean definition
    scanner.registerBeanDefinition("myBean", myBeanDefinition);

    // Register a singleton instance
    scanner.registerSingleton("mySingleton", new MySingleton());
`</pre>

### Declaration

```java
public class ExposingClassPathBeanDefinitionScanner extends ClassPathBeanDefinitionScanner
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.30-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Create an instance with a BeanDefinitionRegistry
    ExposingClassPathBeanDefinitionScanner scanner = new ExposingClassPathBeanDefinitionScanner(registry, useDefaultFilters, environment, resourceLoader);

    // Perform a scan to detect and register beans
    Set<BeanDefinitionHolder> beanDefinitions = scanner.doScan("com.example.package");

    // Register a custom bean definition
    scanner.registerBeanDefinition("myBean", myBeanDefinition);

    // Register a singleton instance
    scanner.registerSingleton("mySingleton", new MySingleton());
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
import io.microsphere.spring.context.annotation.ExposingClassPathBeanDefinitionScanner;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `doScan` |  |
| `checkCandidate` |  |
| `getSingletonBeanRegistry` |  |
| `registerBeanDefinition` |  |
| `registerSingleton` |  |

## See Also

- `ClassPathBeanDefinitionScanner`
- `BeanDefinitionRegistry`
- `SingletonBeanRegistry`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
