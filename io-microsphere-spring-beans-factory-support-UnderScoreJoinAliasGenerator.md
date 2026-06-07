# UnderScoreJoinAliasGenerator

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/UnderScoreJoinAliasGenerator.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/UnderScoreJoinAliasGenerator.java)

## Overview

A class that generates aliases by joining parts with an underscore ("_").



 This class extends the `JoinAliasGenerator` and uses the underscore character as the
separator between parts when generating bean aliases. It is useful in scenarios where bean aliases
need to follow a specific naming convention, such as using underscores to separate logical parts of
the alias name.



 **Example:** If the bean name parts are "userService" and "v1", the generated alias will be
"userService_v1".

### Declaration

```java
public class UnderScoreJoinAliasGenerator extends JoinAliasGenerator
```

**Author:** qi.li

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.24-SNAPSHOT`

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
import io.microsphere.spring.beans.factory.support.UnderScoreJoinAliasGenerator;
```

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
