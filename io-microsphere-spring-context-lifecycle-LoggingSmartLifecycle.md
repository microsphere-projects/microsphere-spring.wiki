# LoggingSmartLifecycle

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.context.lifecycle` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/context/lifecycle/LoggingSmartLifecycle.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/context/lifecycle/LoggingSmartLifecycle.java)

## Overview

A `SmartLifecycle` implementation that logs lifecycle events for debugging and monitoring purposes.



This class extends `AbstractSmartLifecycle` and provides logging capabilities for lifecycle methods such as
`#doStart()` and `#doStop()`. The logging is performed using the `Logger` interface provided by the
MicroSphere logging framework.


### Example Usage



To use this class in a Spring application context, simply define it as a bean:


<pre>{@code

### Declaration

```java
public class LoggingSmartLifecycle extends AbstractSmartLifecycle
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

## Examples

### Example 1

```java
@Bean
public LoggingSmartLifecycle loggingSmartLifecycle() {
    return new LoggingSmartLifecycle();
}
```

### Example 2

```java
@Override
protected void doStart() {
    logger.info("Performing custom startup logic...");
    // custom startup logic
    super.doStart(); // optional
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
import io.microsphere.spring.context.lifecycle.LoggingSmartLifecycle;
```

## See Also

- `AbstractSmartLifecycle`
- `SmartLifecycle`
- `Logger`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
