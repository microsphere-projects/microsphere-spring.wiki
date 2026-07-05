# BeanPropertyChangedEvent

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.context.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/context/event/BeanPropertyChangedEvent.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/context/event/BeanPropertyChangedEvent.java)

## Overview

An event that is published when a property of a bean changes.



This event provides details about the bean whose property changed, the name of the property,
and the old and new values of the property. It can be used to track changes in bean properties
during runtime.


### Example Usage
<pre>
// Create and publish the event when a bean's property changes
BeanPropertyChangedEvent event = new BeanPropertyChangedEvent(myBean, "status", oldStatus, newStatus);
applicationEventPublisher.publishEvent(event);
</pre>

### Declaration

```java
public class BeanPropertyChangedEvent extends ApplicationEvent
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

```java
// Create and publish the event when a bean's property changes
BeanPropertyChangedEvent event = new BeanPropertyChangedEvent(myBean, "status", oldStatus, newStatus);
applicationEventPublisher.publishEvent(event);
```

### Method Examples

#### `getBean`

```java
BeanPropertyChangedEvent event = new BeanPropertyChangedEvent(myBean, "event", null, newValue);
  Object bean = event.getBean();
  assertSame(myBean, bean);
```

#### `getPropertyName`

```java
BeanPropertyChangedEvent event = new BeanPropertyChangedEvent(myBean, "event", null, newValue);
  assertEquals("event", event.getPropertyName());
```

#### `getOldValue`

```java
BeanPropertyChangedEvent event = new BeanPropertyChangedEvent(myBean, "event", null, newValue);
  assertNull(event.getOldValue());
```

#### `getNewValue`

```java
BeanPropertyChangedEvent event = new BeanPropertyChangedEvent(myBean, "event", null, newValue);
  assertSame(newValue, event.getNewValue());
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
import io.microsphere.spring.context.event.BeanPropertyChangedEvent;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getBean` | The constructor |
| `getPropertyName` | Returns the name of the property that was changed. |
| `getOldValue` | Returns the value of the property before the change. |
| `getNewValue` | Returns the value of the property after the change. |

### Method Details

#### `getPropertyName`

```java
public String getPropertyName()
```

Returns the name of the property that was changed.

### Example Usage
<pre>`BeanPropertyChangedEvent event = new BeanPropertyChangedEvent(myBean, "event", null, newValue);
  assertEquals("event", event.getPropertyName());
`</pre>

#### `getOldValue`

```java
public Object getOldValue()
```

Returns the value of the property before the change.

### Example Usage
<pre>`BeanPropertyChangedEvent event = new BeanPropertyChangedEvent(myBean, "event", null, newValue);
  assertNull(event.getOldValue());
`</pre>

#### `getNewValue`

```java
public Object getNewValue()
```

Returns the value of the property after the change.

### Example Usage
<pre>`BeanPropertyChangedEvent event = new BeanPropertyChangedEvent(myBean, "event", null, newValue);
  assertSame(newValue, event.getNewValue());
`</pre>

## See Also

- `ApplicationEvent`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
