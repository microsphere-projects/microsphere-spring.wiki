# HandlerMethodInterceptor

**Type:** `Interface` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.method.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/method/support/HandlerMethodInterceptor.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/method/support/HandlerMethodInterceptor.java)

## Overview

`HandlerMethod` Interceptor that allows for customized `HandlerMethod` execution chains.
Applications can register any number of existing or custom interceptors
for certain groups of handlers, to add common preprocessing behavior
without needing to modify each handler implementation.



A HandlerInterceptor gets called before the appropriate HandlerAdapter
triggers the execution of the handler itself.

### Declaration

```java
public interface HandlerMethodInterceptor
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

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-web</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.web.method.support.HandlerMethodInterceptor;
```

## See Also

- `HandlerMethod`
- `org.springframework.web.servlet.DispatcherServlet`
- `org.springframework.web.reactive.DispatcherHandler`
- `org.springframework.web.servlet.HandlerMapping`
- `org.springframework.web.reactive.HandlerMapping`
- `org.springframework.web.servlet.HandlerAdapter`
- `org.springframework.web.reactive.HandlerAdapter`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
