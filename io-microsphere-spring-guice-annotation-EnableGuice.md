# EnableGuice

**Type:** `Annotation` | **Module:** `microsphere-spring-guice` | **Package:** `io.microsphere.spring.guice.annotation` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-guice/src/main/java/io/microsphere/spring/guice/annotation/EnableGuice.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-guice/src/main/java/io/microsphere/spring/guice/annotation/EnableGuice.java)

## Overview

Enables Google Guice features for the Spring application

### Declaration

```java
public @interface EnableGuice
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.27-SNAPSHOT`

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
    <artifactId>microsphere-spring-guice</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.guice.annotation.EnableGuice;
```

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
