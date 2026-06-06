# DelegatingFactoryBean

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/DelegatingFactoryBean.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/DelegatingFactoryBean.java)

## Overview

A `FactoryBean` implementation that delegates to an existing object instance,
providing lifecycle management and integration with Spring's `ApplicationContext`.




This class is useful when you want to expose an already instantiated object as a Spring bean,
while still benefiting from Spring's lifecycle callbacks (e.g., `InitializingBean`,
`DisposableBean`, etc.).


### Key Features:

  - Delegates bean creation via the `#getObject()` method.
  - Supports initialization through `InitializingBean#afterPropertiesSet()`.
  - Supports destruction callback if the delegate implements `DisposableBean`.
  - Implements Spring's aware interfaces such as `ApplicationContextAware` and
      `BeanNameAware`, delegating calls to the target object if applicable.


### Usage Example:

<pre>{@code
MyService myService = new MyServiceImpl();
DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(myService);

// When used in a Spring configuration:

### Declaration

```java
public class DelegatingFactoryBean implements FactoryBean<Object>, InitializingBean, DisposableBean,
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.23-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
MyService myService = new MyServiceImpl();
DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(myService);

// When used in a Spring configuration:
@Bean
public FactoryBean<MyService> myServiceFactoryBean() {
    return new DelegatingFactoryBean<>(myServiceInstance);
}
```

### Method Examples

#### `getObject`

```java
DisposableBean myBean = new MyDisposableBean();
  DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(myBean);
  // factoryBean.isSingleton() returns true
  // factoryBean.getObject() returns myBean
```

```java
User user = new User();
  // Non-singleton: a new instance may be requested each time
  DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(user, false);
  // factoryBean.isSingleton() returns false
  // factoryBean.getObjectType() returns User.class
```

```java
User user = new User();
  DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(user, false);
  Object obj = factoryBean.getObject();
  // obj is the same instance as user
```

#### `getObjectType`

```java
User user = new User();
  DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(user, false);
  Class<?> type = factoryBean.getObjectType();
  // type is User.class
```

#### `afterPropertiesSet`

```java
DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(myInitializingBean);
  // Triggers delegate's afterPropertiesSet() if it implements InitializingBean
  factoryBean.afterPropertiesSet();
```

#### `setApplicationContext`

```java
DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(myBean);
  // If myBean implements ApplicationContextAware, it will receive the context
  factoryBean.setApplicationContext(applicationContext);
```

#### `setBeanName`

```java
DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(myBean);
  // If myBean implements BeanNameAware, it will receive the name "factoryBean"
  factoryBean.setBeanName("factoryBean");
```

#### `isSingleton`

```java
DelegatingFactoryBean singletonBean = new DelegatingFactoryBean(delegate);
  singletonBean.isSingleton(); // returns true (default)

  DelegatingFactoryBean prototypeBean = new DelegatingFactoryBean(delegate, false);
  prototypeBean.isSingleton(); // returns false
```

#### `destroy`

```java
DisposableBean disposable = new MyDisposableBean();
  DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(disposable);
  // Invokes disposable.destroy()
  factoryBean.destroy();

  User user = new User();
  DelegatingFactoryBean factoryBean2 = new DelegatingFactoryBean(user, false);
  // No-op since User does not implement DisposableBean
  factoryBean2.destroy();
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
import io.microsphere.spring.beans.factory.DelegatingFactoryBean;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getObject` | Creates a new `DelegatingFactoryBean` that wraps the given delegate object |
| `getObjectType` | Returns the type of the delegate object. The type is resolved using |
| `afterPropertiesSet` | Invokes the `InitializingBean#afterPropertiesSet()` callback on the delegate |
| `setApplicationContext` | Sets the `ApplicationContext` and propagates it to the delegate if the delegate |
| `setBeanName` | Sets the bean name and propagates it to the delegate if the delegate implements |
| `isSingleton` | Returns whether this factory bean produces a singleton instance. The value is determined |
| `destroy` | Destroys the delegate by invoking its `DisposableBean#destroy()` method, |

### Method Details

#### `getObject`

```java
public Object getObject()
```

Creates a new `DelegatingFactoryBean` that wraps the given delegate object
as a singleton bean (the default).

### Example Usage
<pre>`DisposableBean myBean = new MyDisposableBean();
  DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(myBean);
  // factoryBean.isSingleton() returns true
  // factoryBean.getObject() returns myBean
`</pre>

#### `getObjectType`

```java
public Class<?> getObjectType()
```

Returns the type of the delegate object. The type is resolved using
`org.springframework.aop.support.AopUtils#getTargetClass(Object)`,
which correctly resolves the target class even for AOP proxies.

### Example Usage
<pre>`User user = new User();
  DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(user, false);
  Class type = factoryBean.getObjectType();
  // type is User.class
`</pre>

#### `afterPropertiesSet`

```java
public void afterPropertiesSet()
```

Invokes the `InitializingBean#afterPropertiesSet()` callback on the delegate
if it implements `InitializingBean`. This allows the delegate to perform
initialization work after all properties have been set by the containing
`org.springframework.beans.factory.BeanFactory`.

### Example Usage
<pre>`DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(myInitializingBean);
  // Triggers delegate's afterPropertiesSet() if it implements InitializingBean
  factoryBean.afterPropertiesSet();
`</pre>

#### `setApplicationContext`

```java
public void setApplicationContext(ApplicationContext context)
```

Sets the `ApplicationContext` and propagates it to the delegate if the delegate
implements any Spring aware interfaces (e.g., `ApplicationContextAware`,
`org.springframework.context.EnvironmentAware`, etc.).

### Example Usage
<pre>`DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(myBean);
  // If myBean implements ApplicationContextAware, it will receive the context
  factoryBean.setApplicationContext(applicationContext);
`</pre>

#### `setBeanName`

```java
public void setBeanName(String name)
```

Sets the bean name and propagates it to the delegate if the delegate implements
`BeanNameAware`.

### Example Usage
<pre>`DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(myBean);
  // If myBean implements BeanNameAware, it will receive the name "factoryBean"
  factoryBean.setBeanName("factoryBean");
`</pre>

#### `isSingleton`

```java
public boolean isSingleton()
```

Returns whether this factory bean produces a singleton instance. The value is determined
by the `singleton` parameter passed to the constructor.

### Example Usage
<pre>`DelegatingFactoryBean singletonBean = new DelegatingFactoryBean(delegate);
  singletonBean.isSingleton(); // returns true (default)

  DelegatingFactoryBean prototypeBean = new DelegatingFactoryBean(delegate, false);
  prototypeBean.isSingleton(); // returns false
`</pre>

#### `destroy`

```java
public void destroy()
```

Destroys the delegate by invoking its `DisposableBean#destroy()` method,
but only if the delegate implements `DisposableBean`. If the delegate does not
implement `DisposableBean`, this method is a no-op.

### Example Usage
<pre>`DisposableBean disposable = new MyDisposableBean();
  DelegatingFactoryBean factoryBean = new DelegatingFactoryBean(disposable);
  // Invokes disposable.destroy()
  factoryBean.destroy();

  User user = new User();
  DelegatingFactoryBean factoryBean2 = new DelegatingFactoryBean(user, false);
  // No-op since User does not implement DisposableBean
  factoryBean2.destroy();
`</pre>

## See Also

- `FactoryBean`
- `InitializingBean`
- `DisposableBean`
- `ApplicationContextAware`
- `BeanNameAware`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
