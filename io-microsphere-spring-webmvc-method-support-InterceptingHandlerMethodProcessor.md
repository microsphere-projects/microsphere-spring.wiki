# InterceptingHandlerMethodProcessor

**Type:** `Class` | **Module:** `microsphere-spring-webmvc` | **Package:** `io.microsphere.spring.webmvc.method.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-webmvc/src/main/java/io/microsphere/spring/webmvc/method/support/InterceptingHandlerMethodProcessor.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-webmvc/src/main/java/io/microsphere/spring/webmvc/method/support/InterceptingHandlerMethodProcessor.java)

## Overview

The `HandlerMethod` processor that callbacks `HandlerMethodAdvice` based on
`HandlerMethodArgumentResolver`, `HandlerMethodReturnValueHandler` and `HandlerInterceptor`.

### Declaration

```java
public class InterceptingHandlerMethodProcessor extends OnceApplicationContextEventListener<WebEndpointMappingsReadyEvent>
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

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-webmvc</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.webmvc.method.support.InterceptingHandlerMethodProcessor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `addInterceptors` |  |
| `supportsParameter` |  |
| `supportsReturnType` |  |
| `resolveArgument` |  |
| `handleReturnValue` |  |
| `preHandle` |  |
| `postHandle` |  |
| `afterCompletion` |  |

## See Also

- `HandlerMethodAdvice`
- `HandlerMethodInterceptor`
- `HandlerMethodArgumentInterceptor`
- `HandlerMethodArgumentResolver`
- `HandlerMethodArgumentResolverComposite`
- `HandlerMethodReturnValueHandler`
- `HandlerMethodReturnValueHandlerComposite`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
