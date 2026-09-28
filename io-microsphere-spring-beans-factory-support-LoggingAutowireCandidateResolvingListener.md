# LoggingAutowireCandidateResolvingListener

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/LoggingAutowireCandidateResolvingListener.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/LoggingAutowireCandidateResolvingListener.java)

## Overview

A logging implementation of the `AutowireCandidateResolvingListener` interface that logs events related to autowire
candidate resolution in Spring bean factories.



This class provides detailed trace-level logging for two key resolution processes:

    - `#suggestedValueResolved(DependencyDescriptor, Object) Suggested value resolution`
    - `#lazyProxyResolved(DependencyDescriptor, String, Object) Lazy proxy resolution`


### Example Usage
When a suggested value is resolved:
<pre>
TRACE: The suggested value for field injection into [class io.microsphere.example.MyService] was resolved : someExpression
</pre>



When a lazy proxy is resolved:
<pre>
TRACE: The lazy proxy[descriptor : method parameter in io.microsphere.example.MyService, bean name : 'myBean'] was resolved : com.sun.proxy.$Proxy12
</pre>



**Note:** This logger uses trace level logging, which should be enabled in your logging configuration to see these messages.

### Declaration

```java
public class LoggingAutowireCandidateResolvingListener implements AutowireCandidateResolvingListener
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.40-SNAPSHOT`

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
TRACE: The suggested value for field injection into [class io.microsphere.example.MyService] was resolved : someExpression
```

### Example 2

```java
TRACE: The lazy proxy[descriptor : method parameter in io.microsphere.example.MyService, bean name : 'myBean'] was resolved : com.sun.proxy.$Proxy12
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
import io.microsphere.spring.beans.factory.support.LoggingAutowireCandidateResolvingListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `suggestedValueResolved` |  |
| `lazyProxyResolved` |  |

## See Also

- `AutowireCandidateResolvingListener`
- `Logger`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
