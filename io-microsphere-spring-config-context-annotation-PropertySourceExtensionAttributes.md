# PropertySourceExtensionAttributes

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.config.context.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/config/context/annotation/PropertySourceExtensionAttributes.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/config/context/annotation/PropertySourceExtensionAttributes.java)

## Overview

`AnnotationAttributes` for the annotation meta-annotated `PropertySourceExtension`

### Declaration

```java
public class PropertySourceExtensionAttributes<A extends Annotation> extends ResolvablePlaceholderAnnotationAttributes<A>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.39-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `getName`

```java
AnnotationAttributes attrs = getAnnotationAttributes(MyConfig.class, ResourcePropertySource.class, environment, false);
  PropertySourceExtensionAttributes<ResourcePropertySource> extensionAttrs =
      new PropertySourceExtensionAttributes<>(attrs, ResourcePropertySource.class, environment);
```

```java
// Given @ResourcePropertySource(name = "test-property-source", value = "classpath*:/META-INF/test/*.properties")
  PropertySourceExtensionAttributes<ResourcePropertySource> attributes = ...;
  String name = attributes.getName(); // "test-property-source"
```

#### `isAutoRefreshed`

```java
// Given @ResourcePropertySource(value = "classpath*:/META-INF/test/*.properties", autoRefreshed = true)
  PropertySourceExtensionAttributes<ResourcePropertySource> attributes = ...;
  boolean autoRefreshed = attributes.isAutoRefreshed(); // true
```

#### `isFirstPropertySource`

```java
// Given @ResourcePropertySource(value = "classpath*:/META-INF/test/*.properties", first = true)
  PropertySourceExtensionAttributes<ResourcePropertySource> attributes = ...;
  boolean first = attributes.isFirstPropertySource(); // true
```

#### `getBeforePropertySourceName`

```java
// Given @ResourcePropertySource(value = "classpath*:/META-INF/test/*.properties",
  //     before = "systemEnvironment")
  PropertySourceExtensionAttributes<ResourcePropertySource> attributes = ...;
  String before = attributes.getBeforePropertySourceName(); // "systemEnvironment"
```

#### `getAfterPropertySourceName`

```java
// Given @ResourcePropertySource(value = "classpath*:/META-INF/test/*.properties",
  //     after = "systemProperties")
  PropertySourceExtensionAttributes<ResourcePropertySource> attributes = ...;
  String after = attributes.getAfterPropertySourceName(); // "systemProperties"
```

#### `getAnnotationType`

```java
PropertySourceExtensionAttributes<ResourcePropertySource> attributes = ...;
  Class<ResourcePropertySource> type = attributes.getAnnotationType();
  // type == ResourcePropertySource.class
```

#### `getValue`

```java
// Given @ResourcePropertySource(value = {"classpath*:/META-INF/test/*.properties"})
  PropertySourceExtensionAttributes<ResourcePropertySource> attributes = ...;
  String[] values = attributes.getValue(); // ["classpath*:/META-INF/test/*.properties"]
```

#### `isIgnoreResourceNotFound`

```java
PropertySourceExtensionAttributes<ResourcePropertySource> attributes = ...;
  Class<? extends Comparator<Resource>> comparatorClass = attributes.getResourceComparatorClass();
  // defaults to DefaultResourceComparator.class
```

```java
// Given @ResourcePropertySource(value = "classpath*:/not-found.properties", ignoreResourceNotFound = true)
  PropertySourceExtensionAttributes<ResourcePropertySource> attributes = ...;
  boolean ignore = attributes.isIgnoreResourceNotFound(); // true
```

#### `getEncoding`

```java
// Given @ResourcePropertySource(value = "classpath*:/META-INF/test/*.properties", encoding = "UTF-8")
  PropertySourceExtensionAttributes<ResourcePropertySource> attributes = ...;
  String encoding = attributes.getEncoding(); // "UTF-8"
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
import io.microsphere.spring.config.context.annotation.PropertySourceExtensionAttributes;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getName` | Constructs a new `PropertySourceExtensionAttributes` instance from the given annotation attributes map, |
| `isAutoRefreshed` | Returns whether the property source should be automatically refreshed when the underlying |
| `isFirstPropertySource` | Returns whether this property source should be placed first in the |
| `getBeforePropertySourceName` | Returns the name of the property source before which this property source should be inserted. |
| `getAfterPropertySourceName` | Returns the name of the property source after which this property source should be inserted. |
| `getAnnotationType` | Returns the annotation type associated with these extension attributes. |
| `getValue` | Returns the resource location values specified by the `value` attribute of the annotation. |
| `isIgnoreResourceNotFound` | Returns the `Comparator` class used to sort the resolved `Resource` instances |
| `getEncoding` | Returns the character encoding to use when reading the property source resources. |

### Method Details

#### `getName`

```java
public final String getName()
```

Constructs a new `PropertySourceExtensionAttributes` instance from the given annotation attributes map,
annotation type, and an optional `PropertyResolver` for resolving placeholders.

### Example Usage
<pre>`AnnotationAttributes attrs = getAnnotationAttributes(MyConfig.class, ResourcePropertySource.class, environment, false);
  PropertySourceExtensionAttributes extensionAttrs =
      new PropertySourceExtensionAttributes<>(attrs, ResourcePropertySource.class, environment);
`</pre>

#### `isAutoRefreshed`

```java
public final boolean isAutoRefreshed()
```

Returns whether the property source should be automatically refreshed when the underlying
resource changes.

### Example Usage
<pre>`// Given @ResourcePropertySource(value = "classpath*:/META-INF/test/*.properties", autoRefreshed = true)
  PropertySourceExtensionAttributes attributes = ...;
  boolean autoRefreshed = attributes.isAutoRefreshed(); // true
`</pre>

#### `isFirstPropertySource`

```java
public final boolean isFirstPropertySource()
```

Returns whether this property source should be placed first in the
`org.springframework.core.env.MutablePropertySources` list.

### Example Usage
<pre>`// Given @ResourcePropertySource(value = "classpath*:/META-INF/test/*.properties", first = true)
  PropertySourceExtensionAttributes attributes = ...;
  boolean first = attributes.isFirstPropertySource(); // true
`</pre>

#### `getBeforePropertySourceName`

```java
public final String getBeforePropertySourceName()
```

Returns the name of the property source before which this property source should be inserted.

### Example Usage
<pre>`// Given @ResourcePropertySource(value = "classpath*:/META-INF/test/*.properties",
  //     before = "systemEnvironment")
  PropertySourceExtensionAttributes attributes = ...;
  String before = attributes.getBeforePropertySourceName(); // "systemEnvironment"
`</pre>

#### `getAfterPropertySourceName`

```java
public final String getAfterPropertySourceName()
```

Returns the name of the property source after which this property source should be inserted.

### Example Usage
<pre>`// Given @ResourcePropertySource(value = "classpath*:/META-INF/test/*.properties",
  //     after = "systemProperties")
  PropertySourceExtensionAttributes attributes = ...;
  String after = attributes.getAfterPropertySourceName(); // "systemProperties"
`</pre>

#### `getAnnotationType`

```java
public final Class<A> getAnnotationType()
```

Returns the annotation type associated with these extension attributes.

### Example Usage
<pre>`PropertySourceExtensionAttributes attributes = ...;
  Class type = attributes.getAnnotationType();
  // type == ResourcePropertySource.class
`</pre>

#### `getValue`

```java
public final String[] getValue()
```

Returns the resource location values specified by the `value` attribute of the annotation.
These are the resource paths from which properties will be loaded.

### Example Usage
<pre>`// Given @ResourcePropertySource(value = {"classpath*:/META-INF/test/*.properties"`)
  PropertySourceExtensionAttributes attributes = ...;
  String[] values = attributes.getValue(); // ["classpath*:/META-INF/test/*.properties"]
}</pre>

#### `isIgnoreResourceNotFound`

```java
public final boolean isIgnoreResourceNotFound()
```

Returns the `Comparator` class used to sort the resolved `Resource` instances
before loading them into the property source.

### Example Usage
<pre>`PropertySourceExtensionAttributes attributes = ...;
  Class> comparatorClass = attributes.getResourceComparatorClass();
  // defaults to DefaultResourceComparator.class
`</pre>

#### `getEncoding`

```java
public final String getEncoding()
```

Returns the character encoding to use when reading the property source resources.

### Example Usage
<pre>`// Given @ResourcePropertySource(value = "classpath*:/META-INF/test/*.properties", encoding = "UTF-8")
  PropertySourceExtensionAttributes attributes = ...;
  String encoding = attributes.getEncoding(); // "UTF-8"
`</pre>

## See Also

- `PropertySourceExtension`
- `ResolvablePlaceholderAnnotationAttributes`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
