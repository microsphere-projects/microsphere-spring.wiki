# NamedBeanHolderComparator

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory.config` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/config/NamedBeanHolderComparator.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/config/NamedBeanHolderComparator.java)

## Overview

A comparator for `NamedBeanHolder` instances, typically used to sort
bean holders based on the order of their contained bean instances.



This comparator delegates the actual comparison logic to
`AnnotationAwareOrderComparator`, which takes into account
the `org.springframework.core.Ordered` interface as well as
the `java.util.Collections#reverseOrder()` if applicable.

### Example Usage
<pre>`List> beanHolders = getBeanHolders();
beanHolders.sort(NamedBeanHolderComparator.INSTANCE);
`</pre>

### Declaration

```java
public class NamedBeanHolderComparator<T> implements Comparator<NamedBeanHolder<T>>
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.26-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
List<NamedBeanHolder<MyBean>> beanHolders = getBeanHolders();
beanHolders.sort(NamedBeanHolderComparator.INSTANCE);
```

### Method Examples

#### `compare`

```java
NamedBeanHolder holder1 = new NamedBeanHolder("bean1", bean1);
  NamedBeanHolder holder2 = new NamedBeanHolder("bean2", bean2);
  int result = NamedBeanHolderComparator.INSTANCE.compare(holder1, holder2);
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
import io.microsphere.spring.beans.factory.config.NamedBeanHolderComparator;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `compare` | Compares two `NamedBeanHolder` instances by delegating to |

### Method Details

#### `compare`

```java
public int compare(NamedBeanHolder<T> o1, NamedBeanHolder<T> o2)
```

Compares two `NamedBeanHolder` instances by delegating to
`AnnotationAwareOrderComparator` using the held bean instances.

### Example Usage
<pre>`NamedBeanHolder holder1 = new NamedBeanHolder("bean1", bean1);
  NamedBeanHolder holder2 = new NamedBeanHolder("bean2", bean2);
  int result = NamedBeanHolderComparator.INSTANCE.compare(holder1, holder2);
`</pre>

## See Also

- `AnnotationAwareOrderComparator`
- `NamedBeanHolder`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
