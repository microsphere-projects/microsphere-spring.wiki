# EnableConfigurationBeanBindings

**Type:** `Annotation` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/annotation/EnableConfigurationBeanBindings.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/annotation/EnableConfigurationBeanBindings.java)

## Overview

A container annotation that holds multiple `EnableConfigurationBeanBinding` annotations.
It is used to apply several configuration bean bindings at once.

### Example Usage

#### Basic Usage
<pre>{@code

### Declaration

```java
public @interface EnableConfigurationBeanBindings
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

```java
@EnableConfigurationBeanBindings(value = {
    @EnableConfigurationBeanBinding(name = "myBean1", value = MyBean1.class),
    @EnableConfigurationBeanBinding(name = "myBean2", value = MyBean2.class)
})
public class MyConfiguration {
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
import io.microsphere.spring.beans.factory.annotation.EnableConfigurationBeanBindings;
```

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
