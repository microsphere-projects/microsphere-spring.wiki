# EnableTTLCaching

**Type:** `Annotation` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.cache.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/cache/annotation/EnableTTLCaching.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/cache/annotation/EnableTTLCaching.java)

## Overview

Enables Spring's caching functionality with TTL (Time-To-Live) support.



This annotation is an extension of Spring's `EnableCaching` and provides additional
Time-To-Live capabilities for cached data. It allows developers to configure the duration
for which cache entries should remain valid, helping manage cache expiration more effectively.


### Example Usage
<pre>{@code

### Declaration

```java
public @interface EnableTTLCaching
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.34-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
@Configuration
@EnableTTLCaching
public class CachingConfig {
    // Cacheable beans and configurations go here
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
import io.microsphere.spring.cache.annotation.EnableTTLCaching;
```

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
