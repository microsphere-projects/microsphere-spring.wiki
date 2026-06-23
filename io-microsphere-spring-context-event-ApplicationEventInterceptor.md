# ApplicationEventInterceptor

**Type:** `Interface` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.context.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/context/event/ApplicationEventInterceptor.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/context/event/ApplicationEventInterceptor.java)

## Overview

An interface used to intercept `ApplicationEvent application events` allowing for pre-processing,
post-processing, or even prevention of event propagation through the
`ApplicationEventInterceptorChain interceptor chain`.



Interceptors can be used to implement cross-cutting concerns such as logging, security checks,
or performance monitoring around the application event handling process.

### Example Usage
<pre>{@code
public class LoggingInterceptor implements ApplicationEventInterceptor {

### Declaration

```java
public interface ApplicationEventInterceptor extends Ordered
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.31-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
public class LoggingInterceptor implements ApplicationEventInterceptor {
    @Override
    public void intercept(ApplicationEvent event, ResolvableType eventType, ApplicationEventInterceptorChain chain) {
        System.out.println("Before handling event: " + event);
        chain.intercept(event, eventType); // Continue the interceptor chain
        System.out.println("After handling event: " + event);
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
import io.microsphere.spring.context.event.ApplicationEventInterceptor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `intercept` |  |
| `intercept` |  |

## See Also

- `ApplicationEvent`
- `ApplicationEventInterceptorChain`
- `Ordered`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
