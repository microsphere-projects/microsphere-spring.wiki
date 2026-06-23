# GenericApplicationListenerAdapter

**Type:** `Interface` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.context.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/context/event/GenericApplicationListenerAdapter.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/context/event/GenericApplicationListenerAdapter.java)

## Overview

An adapter interface that combines the functionalities of `GenericApplicationListener`
and `SmartApplicationListener` to provide a more flexible and extensible way to handle
application events in the Spring context.



Implementing this interface allows a class to be notified of application events while
also providing additional control over event and source type filtering, listener ordering,
and listener identification.

### Example Usage
<pre>{@code
public class MyApplicationListener implements GenericApplicationListenerAdapter {

### Declaration

```java
public interface GenericApplicationListenerAdapter extends GenericApplicationListener, SmartApplicationListener
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.31-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
public class MyApplicationListener implements GenericApplicationListenerAdapter {

    @Override
    public boolean supportsEventType(Class<? extends ApplicationEvent> eventType) {
        return ApplicationReadyEvent.class.isAssignableFrom(eventType);
    }

    @Override
    public boolean supportsSourceType(Class<?> sourceType) {
        return sourceType.equals(MyCustomSource.class);
    }

    @Override
    public void onApplicationEvent(ApplicationEvent event) {
        // Handle the event here
        System.out.println("Received event: " + event);
    }

    @Override
    public int getOrder() {
        return 0; // Custom ordering if needed
    }
}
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
import io.microsphere.spring.context.event.GenericApplicationListenerAdapter;
```

## See Also

- `GenericApplicationListener`
- `SmartApplicationListener`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
