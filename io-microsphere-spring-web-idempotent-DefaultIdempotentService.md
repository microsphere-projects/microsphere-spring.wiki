# DefaultIdempotentService

**Type:** `Class` | **Module:** `microsphere-spring-web` | **Package:** `io.microsphere.spring.web.idempotent` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-web/src/main/java/io/microsphere/spring/web/idempotent/DefaultIdempotentService.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-web/src/main/java/io/microsphere/spring/web/idempotent/DefaultIdempotentService.java)

## Overview

The default `IdempotentService` implementation which uses a weak reference `ConcurrentReferenceHashMap` to
store the new generated token and `WebScope#SESSION session` context to check the duplicated request with same
token.

### Declaration

```java
public class DefaultIdempotentService implements IdempotentService
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.12-SNAPSHOT`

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
    <artifactId>microsphere-spring-web</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.web.idempotent.DefaultIdempotentService;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `generateToken` |  |
| `getToken` |  |
| `checkToken` |  |
| `invalidate` |  |
| `storeToken` |  |
| `destroy` |  |

## See Also

- `IdempotentService`
- `ConcurrentReferenceHashMap`
- `ReferenceType#WEAK`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
