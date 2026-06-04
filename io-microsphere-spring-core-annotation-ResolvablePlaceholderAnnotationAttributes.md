# ResolvablePlaceholderAnnotationAttributes

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.core.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/core/annotation/ResolvablePlaceholderAnnotationAttributes.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/core/annotation/ResolvablePlaceholderAnnotationAttributes.java)

## Overview

The resolvable placeholders of `AnnotationAttributes`

### Declaration

```java
public class ResolvablePlaceholderAnnotationAttributes<A extends Annotation> extends GenericAnnotationAttributes<A>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.22-SNAPSHOT`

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
import io.microsphere.spring.core.annotation.ResolvablePlaceholderAnnotationAttributes;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `of` | Create an instance of `ResolvablePlaceholderAnnotationAttributes` from the specified `Annotation annotation` |
| `of` | Create an instance of `ResolvablePlaceholderAnnotationAttributes` from the specified `Annotation annotation` |
| `of` | Create an instance of `ResolvablePlaceholderAnnotationAttributes` from the specified `Annotation annotation` |
| `ofSet` | Create a `Set set` of `GenericAnnotationAttributes` |

### Method Details

#### `of`

```java
public static <A extends Annotation> ResolvablePlaceholderAnnotationAttributes<A> of(@Nonnull AnnotationAttributes attributes,
                                                                                         @Nullable PropertyResolver propertyResolver)
```

Create an instance of `ResolvablePlaceholderAnnotationAttributes` from the specified `Annotation annotation`

#### `of`

```java
public static <A extends Annotation> ResolvablePlaceholderAnnotationAttributes<A> of(@Nonnull A annotation,
                                                                                         @Nullable PropertyResolver propertyResolver)
```

Create an instance of `ResolvablePlaceholderAnnotationAttributes` from the specified `Annotation annotation`

#### `of`

```java
public static <A extends Annotation> ResolvablePlaceholderAnnotationAttributes<A> of(Map<String, Object> attributes,
                                                                                         Class<A> annotationType,
                                                                                         @Nullable PropertyResolver propertyResolver)
```

Create an instance of `ResolvablePlaceholderAnnotationAttributes` from the specified `Annotation annotation`

#### `ofSet`

```java
public static Set<AnnotationAttributes> ofSet(@Nullable AnnotationAttributes[] attributesArray, @Nullable PropertyResolver propertyResolver)
```

Create a `Set set` of `GenericAnnotationAttributes`

## See Also

- `GenericAnnotationAttributes`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
