# StoringResponseBodyReturnValueInterceptor

**Type:** `Class` | **Module:** `microsphere-spring-webflux` | **Package:** `io.microsphere.spring.webflux.method` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-webflux/src/main/java/io/microsphere/spring/webflux/method/StoringResponseBodyReturnValueInterceptor.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-webflux/src/main/java/io/microsphere/spring/webflux/method/StoringResponseBodyReturnValueInterceptor.java)

## Overview

The `HandlerMethodInterceptor` class stores the return value of `HandlerMethod` before write as the `ResponseBody`
into `RequestAttributes`.

### Declaration

```java
public class StoringResponseBodyReturnValueInterceptor implements HandlerMethodInterceptor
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
    <artifactId>microsphere-spring-webflux</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.webflux.method.StoringResponseBodyReturnValueInterceptor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `afterExecute` |  |

## See Also

- `EnableWebFluxExtension#storeResponseBodyReturnValue()`
- `RequestAttributesUtils#setHandlerMethodReturnValue(RequestAttributes, Method, Object)`
- `RequestAttributesUtils#getHandlerMethodReturnValue(RequestAttributes, HandlerMethod)`
- `HandlerMethodInterceptor`
- `ResponseBody`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
