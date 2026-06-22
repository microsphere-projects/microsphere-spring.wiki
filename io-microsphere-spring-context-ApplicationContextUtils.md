# ApplicationContextUtils

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.context` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/context/ApplicationContextUtils.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/context/ApplicationContextUtils.java)

## Overview

`ApplicationContext` Utilities

### Declaration

```java
public abstract class ApplicationContextUtils implements Utils
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.29-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `asConfigurableApplicationContext`

```java
GenericApplicationContext context = new GenericApplicationContext();
  ConfigurableApplicationContext configurableContext = asConfigurableApplicationContext(context);
  assertSame(context, configurableContext);
```

#### `asConfigurableApplicationContext`

```java
ResourceLoader resourceLoader = context; // context is a GenericApplicationContext
  ConfigurableApplicationContext configurableContext =
      asConfigurableApplicationContext(resourceLoader);
  assertSame(context, configurableContext);
```

#### `asApplicationContext`

```java
GenericApplicationContext context = new GenericApplicationContext();
  ApplicationContext applicationContext = asApplicationContext(context);
  assertSame(context, applicationContext);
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
import io.microsphere.spring.context.ApplicationContextUtils;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `asConfigurableApplicationContext` | The `org.springframework.context.support.ApplicationContextAwareProcessor` Class Name (Internal). |
| `asConfigurableApplicationContext` | Casts the given object to a `ConfigurableApplicationContext` if possible. |
| `asApplicationContext` | Casts the given `BeanFactory` to an `ApplicationContext` if possible. |
| `getApplicationContextAwareProcessor` | Get the `org.springframework.context.support.ApplicationContextAwareProcessor` |
| `getApplicationContextAwareProcessor` | Get the `org.springframework.context.support.ApplicationContextAwareProcessor` |
| `isApplicationContextAwareProcessor` | Is the specified `BeanPostProcessor` is |

### Method Details

#### `asConfigurableApplicationContext`

```java
public static ConfigurableApplicationContext asConfigurableApplicationContext(ApplicationContext context)
```

The `org.springframework.context.support.ApplicationContextAwareProcessor` Class Name (Internal).

#### `asConfigurableApplicationContext`

```java
public static ConfigurableApplicationContext asConfigurableApplicationContext(Object object)
```

Casts the given object to a `ConfigurableApplicationContext` if possible.

### Example Usage
<pre>`ResourceLoader resourceLoader = context; // context is a GenericApplicationContext
  ConfigurableApplicationContext configurableContext =
      asConfigurableApplicationContext(resourceLoader);
  assertSame(context, configurableContext);
`</pre>

#### `asApplicationContext`

```java
public static ApplicationContext asApplicationContext(BeanFactory beanFactory)
```

Casts the given `BeanFactory` to an `ApplicationContext` if possible.

### Example Usage
<pre>`GenericApplicationContext context = new GenericApplicationContext();
  ApplicationContext applicationContext = asApplicationContext(context);
  assertSame(context, applicationContext);
`</pre>

#### `getApplicationContextAwareProcessor`

```java
public static BeanPostProcessor getApplicationContextAwareProcessor(ConfigurableApplicationContext context)
```

Get the `org.springframework.context.support.ApplicationContextAwareProcessor`

#### `getApplicationContextAwareProcessor`

```java
public static BeanPostProcessor getApplicationContextAwareProcessor(BeanFactory beanFactory)
```

Get the `org.springframework.context.support.ApplicationContextAwareProcessor`

#### `isApplicationContextAwareProcessor`

```java
public static boolean isApplicationContextAwareProcessor(Object instance)
```

Is the specified `BeanPostProcessor` is
`org.springframework.context.support.ApplicationContextAwareProcessor`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
