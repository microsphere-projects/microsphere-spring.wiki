# SpringResourceURLConnection

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.net` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/net/SpringResourceURLConnection.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/net/SpringResourceURLConnection.java)

## Overview

Spring `Resource` `URLConnection`

### Declaration

```java
public class SpringResourceURLConnection extends DelegatingURLConnection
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
import io.microsphere.spring.net.SpringResourceURLConnection;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getResource` | Constructs a URL connection to the specified URL. A connection to |

### Method Details

#### `getResource`

```java
public Resource getResource()
```

Constructs a URL connection to the specified URL. A connection to
the object referenced by the URL is not created.

## See Also

- `Resource`
- `ResourceLoader`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
