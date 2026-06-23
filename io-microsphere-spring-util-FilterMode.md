# FilterMode

**Type:** `Enum` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/util/FilterMode.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/util/FilterMode.java)

## Overview

The mode of Filter behaviors.

### Declaration

```java
public enum FilterMode
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.32-SNAPSHOT`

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
import io.microsphere.spring.util.FilterMode;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `valueOf` | Sequential |

### Method Details

#### `valueOf`

```java
public static FilterMode valueOf(Environment environment)
```

Sequential
/
SEQUENTIAL,

/**
Conditional
/
CONDITIONAL;

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
