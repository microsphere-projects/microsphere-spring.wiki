# HyphenAliasGenerator

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/HyphenAliasGenerator.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/HyphenAliasGenerator.java)

## Overview

`HyphenAliasGenerator` is an implementation of `JoinAliasGenerator`
that uses a hyphen ("-") as the separator between bean name parts.




This class is typically used in Spring's bean alias generation process to create aliases
by joining parts of bean names with a hyphen. For example, a bean named "userService"
might be aliased as "user-service" if it's split into parts and joined using this generator.


### Example Usage
<pre>`// Given a bean name "myCustomService"
String[] parts = {"my", "custom", "service"`;
String alias = new HyphenAliasGenerator().generate(parts);
System.out.println(alias); // Output: "my-custom-service"
}</pre>

### Declaration

```java
public class HyphenAliasGenerator extends JoinAliasGenerator
```

**Author:** qi.li

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.30-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Given a bean name "myCustomService"
String[] parts = {"my", "custom", "service"};
String alias = new HyphenAliasGenerator().generate(parts);
System.out.println(alias); // Output: "my-custom-service"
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
import io.microsphere.spring.beans.factory.support.HyphenAliasGenerator;
```

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
