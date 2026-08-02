# ConfigurationBeanAliasGenerator

**Type:** `Interface` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/ConfigurationBeanAliasGenerator.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/ConfigurationBeanAliasGenerator.java)

## Overview

A strategy interface for generating aliases for configuration beans.



Implementations of this interface should provide a consistent and unique alias generation
mechanism based on the provided prefix, bean name, and configuration class.

### Declaration

```java
public interface ConfigurationBeanAliasGenerator
```

**Author:** qi.li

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
import io.microsphere.spring.beans.factory.support.ConfigurationBeanAliasGenerator;
```

## See Also

- `DefaultConfigurationBeanAliasGenerator`
- `HyphenAliasGenerator`
- `UnderScoreJoinAliasGenerator`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
