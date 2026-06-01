# EmbeddedTomcatMergedContextConfiguration

**Type:** `Class` | **Module:** `microsphere-spring-test` | **Package:** `io.microsphere.spring.test.tomcat.embedded` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-test/src/main/java/io/microsphere/spring/test/tomcat/embedded/EmbeddedTomcatMergedContextConfiguration.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-test/src/main/java/io/microsphere/spring/test/tomcat/embedded/EmbeddedTomcatMergedContextConfiguration.java)

## Overview

The `WebMergedContextConfiguration` extension class for `EmbeddedTomcatConfiguration`

### Declaration

```java
class EmbeddedTomcatMergedContextConfiguration extends WebMergedContextConfiguration
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.21-SNAPSHOT`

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
    <artifactId>microsphere-spring-test</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.test.tomcat.embedded.EmbeddedTomcatMergedContextConfiguration;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getPort` | Get the Tomcat port |
| `getContextPath` | Get the Tomcat context path |
| `getBasedir` | Get the Tomcat basedir |
| `getAlternativeWebXml` | Get the Tomcat web.xml |
| `getFeatures` | Get the Tomcat features |

## See Also

- `EmbeddedTomcatConfiguration`
- `WebMergedContextConfiguration`
- `EmbeddedTomcatTestContextBootstrapper`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
