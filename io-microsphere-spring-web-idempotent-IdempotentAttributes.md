# IdempotentAttributes

**Type:** `Class` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.idempotent` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/idempotent/IdempotentAttributes.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/idempotent/IdempotentAttributes.java)

## Overview

`ResolvablePlaceholderAnnotationAttributes` for `Idempotent` annotation

### Declaration

```java
public class IdempotentAttributes extends ResolvablePlaceholderAnnotationAttributes<Idempotent>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.15-SNAPSHOT`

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
import io.microsphere.spring.web.idempotent.IdempotentAttributes;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getTokenName` | Get the token name |
| `getValidatedMethod` | Get the request methods for idempotent validation. |
| `getSource` | Get the request source |
| `getTarget` | Get the request target |
| `isValidatedMethod` | Determine whether the specified request method should be validated |
| `of` | Create the `Idempotent` annotation attributes |
| `of` | Create the `Idempotent` annotation attributes |

### Method Details

#### `isValidatedMethod`

```java
public boolean isValidatedMethod(String method)
```

Determine whether the specified request method should be validated

#### `of`

```java
public static IdempotentAttributes of(Idempotent annotation)
```

Create the `Idempotent` annotation attributes

#### `of`

```java
public static IdempotentAttributes of(Idempotent annotation, @Nullable PropertyResolver propertyResolver)
```

Create the `Idempotent` annotation attributes

## See Also

- `ResolvablePlaceholderAnnotationAttributes`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
