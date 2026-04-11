# ResourceLoaderUtils

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.core.io` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/core/io/ResourceLoaderUtils.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/core/io/ResourceLoaderUtils.java)

## Overview

The utilities class for Spring `ResourceLoader`

### Declaration

```java
public abstract class ResourceLoaderUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.10-SNAPSHOT`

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
import io.microsphere.spring.core.io.ResourceLoaderUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getResourceLoader` | Get the instance of `ResourceLoader` associating `ClassLoaderUtils#getDefaultClassLoader() the default ClassLoader` |
| `getResourceLoader` | Get the instance of `ResourceLoader` associating the specified ClassLoader |
| `getResourcePatternResolver` | Get the instance of `ResourcePatternResolver` associating `ClassLoaderUtils#getDefaultClassLoader() the default Class... |
| `getResourcePatternResolver` | Get the instance of `ResourcePatternResolver` from the specified `ResourceLoader` |

### Method Details

#### `getResourceLoader`

```java
public static ResourceLoader getResourceLoader()
```

Get the instance of `ResourceLoader` associating `ClassLoaderUtils#getDefaultClassLoader() the default ClassLoader`

#### `getResourceLoader`

```java
public static ResourceLoader getResourceLoader(@Nullable ClassLoader classLoader)
```

Get the instance of `ResourceLoader` associating the specified ClassLoader

#### `getResourcePatternResolver`

```java
public static ResourcePatternResolver getResourcePatternResolver()
```

Get the instance of `ResourcePatternResolver` associating `ClassLoaderUtils#getDefaultClassLoader() the default ClassLoader`

#### `getResourcePatternResolver`

```java
public static ResourcePatternResolver getResourcePatternResolver(@Nullable ResourceLoader resourceLoader)
```

Get the instance of `ResourcePatternResolver` from the specified `ResourceLoader`

## See Also

- `ResourceLoader`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
