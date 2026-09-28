# SpringPropertySourcesURLConnectionAdapter

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.net` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/net/SpringPropertySourcesURLConnectionAdapter.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/net/SpringPropertySourcesURLConnectionAdapter.java)

## Overview

The `URLConnection` adapter class is based on the Spring `PropertySources`



The URL pattern : "spring:env:property-sources://{property-name-prefix}/{media-type}":

 - {property-name-prefix} : the prefix of property name, for instance : "microsphere." or "microsphere" 
 - {media-type} : the media type, may be : `#DEFAULT_MEDIA_TYPE "text/properties"`(as default if absent) or "text/yaml"

### Declaration

```java
class SpringPropertySourcesURLConnectionAdapter extends URLConnection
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
import io.microsphere.spring.net.SpringPropertySourcesURLConnectionAdapter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getInputStream` |  |
| `connect` |  |

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
