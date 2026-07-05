# WebScope

**Type:** `Enum` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/util/WebScope.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/util/WebScope.java)

## Overview

The enumeration of scopes for Spring Web

### Declaration

```java
public enum WebScope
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
    <artifactId>microsphere-spring-web</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.web.util.WebScope;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `value` | Request Scope |
| `getAttribute` | Return the request attribute value if present. |
| `setAttribute` | Set the request attribute value. |
| `removeAttribute` | Remove the request attribute by the specified name. |
| `getRequiredAttribute` | Return the request attribute value or if not present raise an |
| `getAttributeOrDefault` | Return the request attribute value, or a default, fallback value. |
| `getAttributeNames` | Get all attribute names in the specified `RequestAttributes`. |
| `clearAttributes` | Clear all attributes in the specified `RequestAttributes`. |
| `valueOf` | Resolve the `WebScope` by the specified scope value |
| `getAttribute` | Get the attribute value by the specified name |
| `setAttribute` | Set the attribute value |
| `removeAttribute` | Remove the attribute by the specified name |
| `getAttributeNames` | Get all attribute names in the specified `RequestAttributes` by the scope |
| `clearAttributes` | Clear all attributes in the specified `RequestAttributes` by the scope |

### Method Details

#### `removeAttribute`

```java
public Object removeAttribute(@Nonnull RequestAttributes requestAttributes, @Nullable String name)
```

Remove the request attribute by the specified name.

#### `getRequiredAttribute`

```java
public <T> T getRequiredAttribute(@Nonnull RequestAttributes requestAttributes, @Nullable String name)
```

Return the request attribute value or if not present raise an
`IllegalArgumentException`.

#### `getAttributeOrDefault`

```java
public <T> T getAttributeOrDefault(@Nonnull RequestAttributes requestAttributes, @Nullable String name,
                                       @Nullable T defaultValue)
```

Return the request attribute value, or a default, fallback value.

#### `getAttributeNames`

```java
public String[] getAttributeNames(@Nonnull RequestAttributes requestAttributes)
```

Get all attribute names in the specified `RequestAttributes`.

#### `clearAttributes`

```java
public void clearAttributes(@Nonnull RequestAttributes requestAttributes)
```

Clear all attributes in the specified `RequestAttributes`.

#### `valueOf`

```java
public static WebScope valueOf(int scope)
```

Resolve the `WebScope` by the specified scope value

#### `getAttributeNames`

```java
public static String[] getAttributeNames(@Nonnull RequestAttributes requestAttributes, int scope)
```

Get all attribute names in the specified `RequestAttributes` by the scope

#### `clearAttributes`

```java
public static void clearAttributes(@Nonnull RequestAttributes requestAttributes, int scope)
```

Clear all attributes in the specified `RequestAttributes` by the scope

## See Also

- `RequestAttributes#SCOPE_REQUEST`
- `RequestAttributes#SCOPE_SESSION`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
