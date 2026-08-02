# EventPublishingBeanBeforeProcessor

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.context.event` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/context/event/EventPublishingBeanBeforeProcessor.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/context/event/EventPublishingBeanBeforeProcessor.java)

## Overview

Bean Before-Event Publishing Processor

### Declaration

```java
class EventPublishingBeanBeforeProcessor implements InstantiationAwareBeanPostProcessor, BeanDefinitionRegistryPostProcessor,
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.37-SNAPSHOT`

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
import io.microsphere.spring.context.event.EventPublishingBeanBeforeProcessor;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `postProcessBeanDefinitionRegistry` |  |
| `postProcessBeanFactory` |  |
| `instantiate` |  |
| `instantiate` |  |
| `instantiate` |  |
| `postProcessPropertyValues` |  |
| `postProcessProperties` |  |
| `postProcessBeforeInitialization` |  |
| `postProcessBeforeDestruction` |  |
| `requiresDestruction` | {@inheritDoc} |

## See Also

- `EventPublishingBeanAfterProcessor`
- `BeanListeners`
- `BeanListener`
- `BeanListenerAdapter`
- `BeanFactoryListeners`
- `BeanFactoryListener`
- `BeanFactoryListenerAdapter`
- `EventPublishingBeanInitializer`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
