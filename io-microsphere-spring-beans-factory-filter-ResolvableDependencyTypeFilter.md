# ResolvableDependencyTypeFilter

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory.filter` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/filter/ResolvableDependencyTypeFilter.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/filter/ResolvableDependencyTypeFilter.java)

## Overview

A `Filter` implementation that evaluates whether a given class is a resolvable dependency type.



This class is used to determine if a specified class can be resolved as a dependency by checking it against a set of known resolvable dependency types.
It is particularly useful in Spring contexts where certain types need to be filtered based on their resolvability.


### Example Usage
<pre>`ConfigurableListableBeanFactory beanFactory = ...; // Obtain from Spring context
ResolvableDependencyTypeFilter filter = new ResolvableDependencyTypeFilter(beanFactory);

Class dependencyType = MyService.class;
boolean isResolvable = filter.accept(dependencyType);  // Returns true if MyService is a resolvable dependency
`</pre>

### Declaration

```java
public class ResolvableDependencyTypeFilter implements Filter<Class<?>>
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

```java
ConfigurableListableBeanFactory beanFactory = ...; // Obtain from Spring context
ResolvableDependencyTypeFilter filter = new ResolvableDependencyTypeFilter(beanFactory);

Class<?> dependencyType = MyService.class;
boolean isResolvable = filter.accept(dependencyType);  // Returns true if MyService is a resolvable dependency
```

### Method Examples

#### `get`

```java
ConfigurableListableBeanFactory beanFactory = applicationContext.getBeanFactory();
  ResolvableDependencyTypeFilter filter = new ResolvableDependencyTypeFilter(beanFactory);
```

```java
DefaultListableBeanFactory beanFactory = new DefaultListableBeanFactory();
  ResolvableDependencyTypeFilter filter = new ResolvableDependencyTypeFilter(beanFactory);
```

```java
ConfigurableApplicationContext context = ...;
  ResolvableDependencyTypeFilter filter = ResolvableDependencyTypeFilter.get(context.getBeanFactory());
```

#### `accept`

```java
ResolvableDependencyTypeFilter filter = ResolvableDependencyTypeFilter.get(beanFactory);
  assertTrue(filter.accept(BeanFactory.class));
  assertTrue(filter.accept(ApplicationContext.class));
  assertFalse(filter.accept(MyCustomClass.class));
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
import io.microsphere.spring.beans.factory.filter.ResolvableDependencyTypeFilter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `get` | Constructs a new `ResolvableDependencyTypeFilter` from a `ConfigurableListableBeanFactory`. |
| `accept` | Determines whether the given class is assignable to any of the known resolvable dependency types. |

### Method Details

#### `get`

```java
public static ResolvableDependencyTypeFilter get(@Nullable BeanFactory beanFactory)
```

Constructs a new `ResolvableDependencyTypeFilter` from a `ConfigurableListableBeanFactory`.
The factory is converted to a `DefaultListableBeanFactory` internally, and the filter
registers itself as a singleton bean in the factory.

### Example Usage
<pre>`ConfigurableListableBeanFactory beanFactory = applicationContext.getBeanFactory();
  ResolvableDependencyTypeFilter filter = new ResolvableDependencyTypeFilter(beanFactory);
`</pre>

#### `accept`

```java
public boolean accept(Class<?> classToFilter)
```

Determines whether the given class is assignable to any of the known resolvable dependency types.
Returns `true` if the class matches a resolvable dependency type, `false` otherwise.

### Example Usage
<pre>`ResolvableDependencyTypeFilter filter = ResolvableDependencyTypeFilter.get(beanFactory);
  assertTrue(filter.accept(BeanFactory.class));
  assertTrue(filter.accept(ApplicationContext.class));
  assertFalse(filter.accept(MyCustomClass.class));
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
