# ListenableAutowireCandidateResolver

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory.support` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/ListenableAutowireCandidateResolver.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/support/ListenableAutowireCandidateResolver.java)

## Overview

A decorator implementation of `AutowireCandidateResolver` that allows listening to the autowire candidate
resolution process via `AutowireCandidateResolvingListener`.



This class enables enhanced visibility into the Spring dependency resolution mechanism by allowing external
listeners to observe and react to events during autowiring. It wraps the original resolver and delegates all calls
to it while notifying registered listeners about various resolution stages.

### Key Features

    - Wraps the existing `AutowireCandidateResolver` in a Spring bean factory
    - Supports dynamic registration of resolving listeners
    - Provides lifecycle integration through `BeanFactoryPostProcessor`
    - Configurable via environment properties (e.g., enable/disable)


### Example Usage
<pre>`// Register as infrastructure bean
ListenableAutowireCandidateResolver.register(applicationContext);

// Add custom listener
ListenableAutowireCandidateResolver resolver = beanFactory.getBean(ListenableAutowireCandidateResolver.class);
resolver.addListener((descriptor, candidates) -> {
    System.out.println("Resolved candidates for " + descriptor.getDependencyType());
`);
}</pre>

### Configuration
Enable the resolver using property configuration:
<pre>`microsphere.spring.listenable-autowire-candidate-resolver.enabled=true
`</pre>

### Declaration

```java
public class ListenableAutowireCandidateResolver implements AutowireCandidateResolver, BeanFactoryPostProcessor,
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.22-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Example 1

```java
// Register as infrastructure bean
ListenableAutowireCandidateResolver.register(applicationContext);

// Add custom listener
ListenableAutowireCandidateResolver resolver = beanFactory.getBean(ListenableAutowireCandidateResolver.class);
resolver.addListener((descriptor, candidates) -> {
    System.out.println("Resolved candidates for " + descriptor.getDependencyType());
});
```

### Example 2

```java
microsphere.spring.listenable-autowire-candidate-resolver.enabled=true
```

### Method Examples

#### `addListener`

```java
ListenableAutowireCandidateResolver resolver = resolverProvider.getIfAvailable();
  resolver.addListener(new LoggingAutowireCandidateResolvingListener());
```

#### `addListeners`

```java
ListenableAutowireCandidateResolver resolver = resolverProvider.getIfAvailable();
  AutowireCandidateResolvingListener[] listeners = new AutowireCandidateResolvingListener[]{
      new LoggingAutowireCandidateResolvingListener()
  };
  resolver.addListeners(listeners);
```

#### `addListeners`

```java
ListenableAutowireCandidateResolver resolver = resolverProvider.getIfAvailable();
  List<AutowireCandidateResolvingListener> listeners = new ArrayList<>();
  listeners.add(new LoggingAutowireCandidateResolvingListener());
  resolver.addListeners(listeners);
```

#### `isAutowireCandidate`

```java
ListenableAutowireCandidateResolver resolver = resolverProvider.getIfAvailable();
  Field field = findField(MyService.class, "testBean");
  DependencyDescriptor descriptor = new DependencyDescriptor(field, true);
  BeanDefinitionHolder holder = new BeanDefinitionHolder(beanDefinition, "testBean");
  boolean candidate = resolver.isAutowireCandidate(holder, descriptor);
```

#### `getSuggestedValue`

```java
// A listener that captures the resolved suggested value for @Value fields:
  public void suggestedValueResolved(DependencyDescriptor descriptor, Object suggestedValue) {
      if (descriptor.getAnnotation(Value.class) != null && suggestedValue instanceof String) {
          String resolved = environment.resolvePlaceholders((String) suggestedValue);
      }
  }
```

#### `getLazyResolutionProxyIfNecessary`

```java
// An @Lazy-annotated field will trigger lazy proxy creation:
  @Autowired
  @Qualifier("testBean")
  @Lazy
  private TestBean testBean;
  // The resolver returns a proxy that defers actual bean resolution
```

#### `postProcessBeanFactory`

```java
// Typically invoked automatically by Spring during context initialization.
  // After postProcessBeanFactory, the resolver is installed in the bean factory:
  ListenableAutowireCandidateResolver resolver = resolverProvider.getIfAvailable();
  AutowireCandidateResolver actual = beanFactory.getAutowireCandidateResolver();
  assertSame(actual, resolver);
```

#### `setEnvironment`

```java
// Typically called automatically by Spring's EnvironmentAware callback.
  // The environment can be configured with the enabling property:
  //   microsphere.spring.listenable-autowire-candidate-resolver.enabled=true
```

#### `setBeanName`

```java
// Typically called automatically by Spring's BeanNameAware callback.
  // The bean is registered as an infrastructure bean:
  ListenableAutowireCandidateResolver.register(applicationContext);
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
import io.microsphere.spring.beans.factory.support.ListenableAutowireCandidateResolver;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `addListener` | The prefix of the property name of `ListenableAutowireCandidateResolver` |
| `addListeners` | Adds an array of `AutowireCandidateResolvingListener` instances to this resolver. |
| `addListeners` | Adds a list of `AutowireCandidateResolvingListener` instances to this resolver. |
| `isAutowireCandidate` | {@inheritDoc} |
| `isRequired` | {@inheritDoc} |
| `hasQualifier` | {@inheritDoc} |
| `getSuggestedValue` | {@inheritDoc} |
| `getLazyResolutionProxyIfNecessary` | {@inheritDoc} |
| `cloneIfNecessary` | {@inheritDoc} |
| `postProcessBeanFactory` | {@inheritDoc} |
| `setEnvironment` | {@inheritDoc} |
| `setBeanName` | {@inheritDoc} |
| `wrap` | Wraps `AutowireCandidateResolver` as the `ListenableAutowireCandidateResolver` and then register to |
| `isEnabled` | Determine whether the `ListenableAutowireCandidateResolver` is enabled or not |
| `register` | Register the `ListenableAutowireCandidateResolver` as the infrastructure bean |

### Method Details

#### `addListener`

```java
public void addListener(AutowireCandidateResolvingListener one, AutowireCandidateResolvingListener... more)
```

The prefix of the property name of `ListenableAutowireCandidateResolver`
/
public static final String PROPERTY_NAME_PREFIX = MICROSPHERE_SPRING_PROPERTY_NAME_PREFIX + "listenable-autowire-candidate-resolver.";

private static final String DEFAULT_ENABLED = "false";

/**
The property name of `ListenableAutowireCandidateResolver` to be 'enabled'
/

#### `addListeners`

```java
public void addListeners(AutowireCandidateResolvingListener[] listeners)
```

Adds an array of `AutowireCandidateResolvingListener` instances to this resolver.

### Example Usage
<pre>`ListenableAutowireCandidateResolver resolver = resolverProvider.getIfAvailable();
  AutowireCandidateResolvingListener[] listeners = new AutowireCandidateResolvingListener[]{
      new LoggingAutowireCandidateResolvingListener()
  `;
  resolver.addListeners(listeners);
}</pre>

#### `addListeners`

```java
public void addListeners(List<AutowireCandidateResolvingListener> listeners)
```

Adds a list of `AutowireCandidateResolvingListener` instances to this resolver.

### Example Usage
<pre>`ListenableAutowireCandidateResolver resolver = resolverProvider.getIfAvailable();
  List listeners = new ArrayList<>();
  listeners.add(new LoggingAutowireCandidateResolvingListener());
  resolver.addListeners(listeners);
`</pre>

#### `isAutowireCandidate`

```java
public boolean isAutowireCandidate(BeanDefinitionHolder bdHolder, DependencyDescriptor descriptor)
```

{@inheritDoc}


Delegates to the wrapped `AutowireCandidateResolver` to determine whether
the given bean definition qualifies as an autowire candidate for the specified descriptor.

### Example Usage
<pre>`ListenableAutowireCandidateResolver resolver = resolverProvider.getIfAvailable();
  Field field = findField(MyService.class, "testBean");
  DependencyDescriptor descriptor = new DependencyDescriptor(field, true);
  BeanDefinitionHolder holder = new BeanDefinitionHolder(beanDefinition, "testBean");
  boolean candidate = resolver.isAutowireCandidate(holder, descriptor);
`</pre>

#### `getSuggestedValue`

```java
public Object getSuggestedValue(DependencyDescriptor descriptor)
```

{@inheritDoc}


Delegates to the wrapped `AutowireCandidateResolver` to obtain the suggested value
for the given dependency descriptor, then notifies all registered
`AutowireCandidateResolvingListener listeners` via
`AutowireCandidateResolvingListener#suggestedValueResolved(DependencyDescriptor, Object)`.

### Example Usage
<pre>`// A listener that captures the resolved suggested value for @Value fields:
  public void suggestedValueResolved(DependencyDescriptor descriptor, Object suggestedValue) {
      if (descriptor.getAnnotation(Value.class) != null && suggestedValue instanceof String) {
          String resolved = environment.resolvePlaceholders((String) suggestedValue);
      `
  }
}</pre>

#### `getLazyResolutionProxyIfNecessary`

```java
public Object getLazyResolutionProxyIfNecessary(DependencyDescriptor descriptor, String beanName)
```

{@inheritDoc}


Delegates to the wrapped `AutowireCandidateResolver` to obtain a lazy resolution proxy
if needed for the given dependency descriptor, then notifies all registered
`AutowireCandidateResolvingListener listeners` via
`AutowireCandidateResolvingListener#lazyProxyResolved(DependencyDescriptor, String, Object)`.

### Example Usage
<pre>{@code
  // An @Lazy-annotated field will trigger lazy proxy creation:

#### `postProcessBeanFactory`

```java
public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory)
```

{@inheritDoc}


Wraps the `AutowireCandidateResolver` of the given `ConfigurableListableBeanFactory`
with this listenable resolver during the `BeanFactoryPostProcessor` lifecycle.

### Example Usage
<pre>`// Typically invoked automatically by Spring during context initialization.
  // After postProcessBeanFactory, the resolver is installed in the bean factory:
  ListenableAutowireCandidateResolver resolver = resolverProvider.getIfAvailable();
  AutowireCandidateResolver actual = beanFactory.getAutowireCandidateResolver();
  assertSame(actual, resolver);
`</pre>

#### `setEnvironment`

```java
public void setEnvironment(Environment environment)
```

{@inheritDoc}


Stores the `Environment` for later use in determining whether this resolver is
`#isEnabled(Environment) enabled` and for resolving configuration properties.

### Example Usage
<pre>`// Typically called automatically by Spring's EnvironmentAware callback.
  // The environment can be configured with the enabling property:
  //   microsphere.spring.listenable-autowire-candidate-resolver.enabled=true
`</pre>

#### `setBeanName`

```java
public void setBeanName(String name)
```

{@inheritDoc}


Stores the bean name assigned to this resolver instance for logging and diagnostics.

### Example Usage
<pre>`// Typically called automatically by Spring's BeanNameAware callback.
  // The bean is registered as an infrastructure bean:
  ListenableAutowireCandidateResolver.register(applicationContext);
`</pre>

#### `wrap`

```java
public void wrap(BeanFactory beanFactory)
```

Wraps `AutowireCandidateResolver` as the `ListenableAutowireCandidateResolver` and then register to
the given `DefaultListableBeanFactory`

#### `isEnabled`

```java
public static boolean isEnabled(Environment environment)
```

Determine whether the `ListenableAutowireCandidateResolver` is enabled or not

#### `register`

```java
public static void register(ConfigurableApplicationContext applicationContext)
```

Register the `ListenableAutowireCandidateResolver` as the infrastructure bean

## See Also

- `AutowireCandidateResolver`
- `AutowireCandidateResolvingListener`
- `CompositeAutowireCandidateResolvingListener`
- `DefaultListableBeanFactory#setAutowireCandidateResolver(AutowireCandidateResolver)`
- `BeanFactoryPostProcessor`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
