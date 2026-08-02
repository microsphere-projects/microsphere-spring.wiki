# ListenableConfigurableEnvironmentInitializer

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.core.env` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/core/env/ListenableConfigurableEnvironmentInitializer.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/core/env/ListenableConfigurableEnvironmentInitializer.java)

## Overview

An `ApplicationContextInitializer` implementation that initializes `ConfigurableEnvironment`
with `ListenableConfigurableEnvironment` to enable listening for environment changes.

### Configuration Properties

    - `microsphere.spring.listenable-environment.enabled` -
        Whether to enable the `ListenableConfigurableEnvironment` (default: `false`).


### Example Usage
#### 1. Configuration


** application.properties (Spring Boot):**
<pre>
microsphere.spring.listenable-environment.enabled=true
</pre>



** spring.factories (Spring Boot):**
<pre>`org.springframework.context.ApplicationContextInitializer=\
io.microsphere.spring.beans.factory.support.ListenableConfigurableEnvironmentInitializer
`</pre>

#### 2. Programmatic
<pre>`new SpringApplicationBuilder(MyApplication.class)
 .initializers(new ListenableConfigurableEnvironmentInitializer())
 .properties("microsphere.spring.listenable-environment.enabled=true")
 .run(args);
`</pre>

### Declaration

```java
public class ListenableConfigurableEnvironmentInitializer extends ConfigurableApplicationContextInitializer
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.37-SNAPSHOT`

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
org.springframework.context.ApplicationContextInitializer=\
io.microsphere.spring.beans.factory.support.ListenableConfigurableEnvironmentInitializer
```

### Example 2

```java
new SpringApplicationBuilder(MyApplication.class)
 .initializers(new ListenableConfigurableEnvironmentInitializer())
 .properties("microsphere.spring.listenable-environment.enabled=true")
 .run(args);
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
import io.microsphere.spring.core.env.ListenableConfigurableEnvironmentInitializer;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getEnabledPropertyName` |  |
| `getDefaultEnabled` |  |

## See Also

- `ListenableConfigurableEnvironment`
- `EnvironmentListener`
- `ProfileListener`
- `PropertyResolverListener`
- `ApplicationContextInitializer`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
