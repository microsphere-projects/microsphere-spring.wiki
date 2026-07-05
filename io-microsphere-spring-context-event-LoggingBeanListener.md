# LoggingBeanListener

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.context.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/context/event/LoggingBeanListener.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/context/event/LoggingBeanListener.java)

## Overview

A `BeanListener` implementation that provides comprehensive logging for various bean lifecycle events.



This class logs events at different stages of a bean's lifecycle, including bean definition readiness,
instantiation, property value setup, initialization, and destruction. All log messages are generated using the
`io.microsphere.logging.Logger` interface, and can be controlled based on the active logging level.


### Logged Events

    - `#onBeanDefinitionReady(String, RootBeanDefinition)` - When a bean definition is ready.
    - `#onBeforeBeanInstantiate(String, RootBeanDefinition)` - Before a bean is instantiated.
    - `#onBeforeBeanInstantiate(String, RootBeanDefinition, Constructor, Object[])` - Before a bean is
    instantiated using a specific constructor.
    - `#onBeforeBeanInstantiate(String, RootBeanDefinition, Object, Method, Object[])` - Before a bean is
    instantiated using a factory method.
    - `#onAfterBeanInstantiated(String, RootBeanDefinition, Object)` - After a bean has been instantiated.
    - `#onBeanPropertyValuesReady(String, Object, PropertyValues)` - When property values are ready for a bean.
    - `#onBeforeBeanInitialize(String, Object)` - Before a bean is initialized.
    - `#onAfterBeanInitialized(String, Object)` - After a bean has been initialized.
    - `#onBeanReady(String, Object)` - When a bean is fully ready for use.
    - `#onBeforeBeanDestroy(String, Object)` - Before a bean is destroyed.
    - `#onAfterBeanDestroy(String, Object)` - After a bean has been destroyed.


### Logging Examples

#### Basic Logging
When a bean is instantiated:
<pre>
onBeforeBeanInstantiate - bean name : exampleBean , definition : RootBeanDefinition...
</pre>

#### Constructor-based Instantiation
When a bean is instantiated using a specific constructor:
<pre>
onBeforeBeanInstantiate - bean name : exampleBean , definition : RootBeanDefinition... , constructor : public ExampleBean(String arg) , args : [testArg]
</pre>

#### Factory Method-based Instantiation
When a bean is created using a factory method:
<pre>
onBeforeBeanInstantiate - bean name : exampleBean , definition : RootBeanDefinition... , factoryBean : com.example.FactoryBean@12345 , factoryMethod : createBean , args : [testArg]
</pre>

#### Property Injection
When property values are set on a bean:
<pre>
onBeanPropertyValuesReady - bean name : exampleBean , instance : com.example.ExampleBean@67890 , PropertyValues : {name=testValue}
</pre>

#### Bean Initialization
Before and after bean initialization:
<pre>
onBeforeBeanInitialize - bean name : exampleBean , instance : com.example.ExampleBean@67890
onAfterBeanInitialized - bean name : exampleBean , instance : com.example.ExampleBean@67890
</pre>

#### Bean Destruction
Before and after bean destruction:
<pre>
onBeforeBeanDestroy - bean name : exampleBean , instance : com.example.ExampleBean@67890
onAfterBeanDestroy - bean name : exampleBean , instance : com.example.ExampleBean@67890
</pre>




These logs help in debugging and understanding the Spring bean lifecycle, especially useful in complex applications
where bean creation and management need to be closely monitored.

### Declaration

```java
public class LoggingBeanListener implements BeanListener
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

## Examples

### Example 1

```java
onBeforeBeanInstantiate - bean name : exampleBean , definition : RootBeanDefinition...
```

### Example 2

```java
onBeforeBeanInstantiate - bean name : exampleBean , definition : RootBeanDefinition... , constructor : public ExampleBean(String arg) , args : [testArg]
```

### Example 3

```java
onBeforeBeanInstantiate - bean name : exampleBean , definition : RootBeanDefinition... , factoryBean : com.example.FactoryBean@12345 , factoryMethod : createBean , args : [testArg]
```

### Example 4

```java
onBeanPropertyValuesReady - bean name : exampleBean , instance : com.example.ExampleBean@67890 , PropertyValues : {name=testValue}
```

### Example 5

```java
onBeforeBeanInitialize - bean name : exampleBean , instance : com.example.ExampleBean@67890
onAfterBeanInitialized - bean name : exampleBean , instance : com.example.ExampleBean@67890
```

### Example 6

```java
onBeforeBeanDestroy - bean name : exampleBean , instance : com.example.ExampleBean@67890
onAfterBeanDestroy - bean name : exampleBean , instance : com.example.ExampleBean@67890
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
import io.microsphere.spring.context.event.LoggingBeanListener;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `supports` |  |
| `onBeanDefinitionReady` |  |
| `onBeforeBeanInstantiate` |  |
| `onBeforeBeanInstantiate` |  |
| `onBeforeBeanInstantiate` |  |
| `onAfterBeanInstantiated` |  |
| `onBeanPropertyValuesReady` |  |
| `onBeforeBeanInitialize` |  |
| `onAfterBeanInitialized` |  |
| `onBeanReady` |  |
| `onBeforeBeanDestroy` |  |
| `onAfterBeanDestroy` |  |

## See Also

- `EventPublishingBeanInitializer`
- `EventPublishingBeanBeforeProcessor`
- `EventPublishingBeanAfterProcessor`
- `BeanListeners`
- `BeanListener`
- `BeanListenerAdapter`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
