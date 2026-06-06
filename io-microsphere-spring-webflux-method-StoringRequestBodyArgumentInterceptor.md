# StoringRequestBodyArgumentInterceptor

**Type:** `Class` | **Module:** `microsphere-spring-webflux` | **Package:** `io.microsphere.spring.webflux.method` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-webflux/src/main/java/io/microsphere/spring/webflux/method/StoringRequestBodyArgumentInterceptor.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-webflux/src/main/java/io/microsphere/spring/webflux/method/StoringRequestBodyArgumentInterceptor.java)

## Overview

The `HandlerMethodArgumentInterceptor` class stores the `MethodParameter argument` of `HandlerMethod` that annotated `RequestBody`
into `RequestAttributes`.

### Declaration

```java
public class StoringRequestBodyArgumentInterceptor implements HandlerMethodArgumentInterceptor
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.23-SNAPSHOT`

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
    <artifactId>microsphere-spring-webflux</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.webflux.method.StoringRequestBodyArgumentInterceptor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `afterResolveArgument` |  |

## See Also

- `EnableWebFluxExtension#storeRequestBodyArgument()`
- `RequestAttributesUtils#setHandlerMethodRequestBodyArgument(RequestAttributes, Method, Object)`
- `RequestAttributesUtils#getHandlerMethodRequestBodyArgument(RequestAttributes, HandlerMethod)`
- `HandlerMethodArgumentInterceptor`
- `RequestBody`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
