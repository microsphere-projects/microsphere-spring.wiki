# DefaultBeanDependencyResolver

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/DefaultBeanDependencyResolver.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/DefaultBeanDependencyResolver.java)

## Overview

Default `BeanDependencyResolver`

### Declaration

```java
public class DefaultBeanDependencyResolver implements BeanDependencyResolver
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

### Method Examples

#### `resolve`

```java
ConfigurableListableBeanFactory beanFactory = ...;
  ExecutorService executorService = Executors.newSingleThreadExecutor();
  DefaultBeanDependencyResolver resolver = new DefaultBeanDependencyResolver(beanFactory, executorService);
```

```java
ConfigurableListableBeanFactory beanFactory = ...;
  ExecutorService executorService = Executors.newSingleThreadExecutor();
  DefaultBeanDependencyResolver resolver = new DefaultBeanDependencyResolver(beanFactory, executorService);
  Map<String, Set<String>> dependentBeanNamesMap = resolver.resolve(beanFactory);
  // dependentBeanNamesMap contains bean name -> set of transitive dependency bean names
```

```java
ConfigurableListableBeanFactory beanFactory = ...;
  ExecutorService executorService = Executors.newSingleThreadExecutor();
  DefaultBeanDependencyResolver resolver = new DefaultBeanDependencyResolver(beanFactory, executorService);
  RootBeanDefinition beanDefinition = (RootBeanDefinition) beanFactory.getMergedBeanDefinition("myBean");
  Set<String> dependencies = resolver.resolve("myBean", beanDefinition, beanFactory);
  // dependencies contains the names of beans that "myBean" depends on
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
import io.microsphere.spring.beans.factory.DefaultBeanDependencyResolver;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `resolve` | Construct a new `DefaultBeanDependencyResolver` with the given `BeanFactory` |

### Method Details

#### `resolve`

```java
public Set<String> resolve(String beanName, RootBeanDefinition mergedBeanDefinition, ConfigurableListableBeanFactory bf)
```

Construct a new `DefaultBeanDependencyResolver` with the given `BeanFactory`
and `ExecutorService` for parallel dependency resolution.

### Example Usage
<pre>`ConfigurableListableBeanFactory beanFactory = ...;
  ExecutorService executorService = Executors.newSingleThreadExecutor();
  DefaultBeanDependencyResolver resolver = new DefaultBeanDependencyResolver(beanFactory, executorService);
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
