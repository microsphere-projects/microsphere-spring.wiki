# AutowireCandidateResolvingListener

**Type:** `Interface` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/AutowireCandidateResolvingListener.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/AutowireCandidateResolvingListener.java)

## Overview

The Event Listener interface for the resolving processing including:

    - `AutowireCandidateResolver#getSuggestedValue(DependencyDescriptor) resolving suggested value`
    - `AutowireCandidateResolver#getLazyResolutionProxyIfNecessary(DependencyDescriptor, String) resolving lazy proxy`


### Example Usage



Implementing this interface to handle events when a suggested value is resolved:
<pre>{@code
public class MyAutowireCandidateResolvingListener implements AutowireCandidateResolvingListener {

### Declaration

```java
public interface AutowireCandidateResolvingListener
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

## Examples

```java
public class MyAutowireCandidateResolvingListener implements AutowireCandidateResolvingListener {
    @Override
    public void suggestedValueResolved(DependencyDescriptor descriptor, Object suggestedValue) {
        System.out.println("Suggested value for " + descriptor + " is: " + suggestedValue);
    }

    @Override
    public void lazyProxyResolved(DependencyDescriptor descriptor, String beanName, Object proxy) {
        System.out.println("Lazy proxy for " + descriptor + " in bean " + beanName + " is: " + proxy);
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
import io.microsphere.spring.beans.factory.support.AutowireCandidateResolvingListener;
```

## See Also

- `ListenableAutowireCandidateResolver`
- `LoggingAutowireCandidateResolvingListener`
- `AutowireCandidateResolver`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
