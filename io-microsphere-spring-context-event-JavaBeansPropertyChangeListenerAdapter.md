# JavaBeansPropertyChangeListenerAdapter

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.context.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/context/event/JavaBeansPropertyChangeListenerAdapter.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/context/event/JavaBeansPropertyChangeListenerAdapter.java)

## Overview

An adapter class that bridges JavaBeans `PropertyChangeListener` with Spring's event publishing mechanism.
This class converts a JavaBeans `PropertyChangeEvent` into a Spring application event
(`BeanPropertyChangedEvent`) and publishes it using the provided `ApplicationEventPublisher`.

### Example Usage
<pre>`ConfigurableApplicationContext context = ...; // typically provided by Spring
JavaBeansPropertyChangeListenerAdapter listenerAdapter = new JavaBeansPropertyChangeListenerAdapter(context);

User user = new User();

context.addApplicationListener((ApplicationListener) event -> {
user.setName((String) event.getNewValue());
`);

assertNull(user.getName());

PropertyChangeSupport support = new PropertyChangeSupport(user);
support.addPropertyChangeListener(listenerAdapter);

String userName = "my-name";

support.firePropertyChange("name", user.getName(), userName);

assertEquals(userName, user.getName());
}</pre>

### Declaration

```java
public class JavaBeansPropertyChangeListenerAdapter implements PropertyChangeListener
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

```java
ConfigurableApplicationContext context = ...; // typically provided by Spring
JavaBeansPropertyChangeListenerAdapter listenerAdapter = new JavaBeansPropertyChangeListenerAdapter(context);

User user = new User();

context.addApplicationListener((ApplicationListener<BeanPropertyChangedEvent>) event -> {
user.setName((String) event.getNewValue());
});

assertNull(user.getName());

PropertyChangeSupport support = new PropertyChangeSupport(user);
support.addPropertyChangeListener(listenerAdapter);

String userName = "my-name";

support.firePropertyChange("name", user.getName(), userName);

assertEquals(userName, user.getName());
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
import io.microsphere.spring.context.event.JavaBeansPropertyChangeListenerAdapter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `propertyChange` |  |

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
