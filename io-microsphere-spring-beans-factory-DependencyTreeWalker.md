# DependencyTreeWalker

**Type:** `Class` | **Module:** `microsphere-spring-context` | **Package:** `io.microsphere.spring.beans.factory` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/DependencyTreeWalker.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-context/src/main/java/io/microsphere/spring/beans/factory/DependencyTreeWalker.java)

## Overview

`Dependency` Tree Walker

### Declaration

```java
public class DependencyTreeWalker
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.29-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

### Method Examples

#### `walk`

```java
DependencyTreeWalker walker = new DependencyTreeWalker();
  Dependency a = Dependency.create("A");
  a.addChild("B")
   .addChild("C")
   .child("C")
   .addChildren("D", "E").addChild("B");
  // Before walk: A[B, C[D, E, B]]
  walker.walk(a);
  // After walk:  A[C[D, E, B]]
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
import io.microsphere.spring.beans.factory.DependencyTreeWalker;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `walk` | Walks the given `Dependency` tree, merging duplicate children into their siblings |

### Method Details

#### `walk`

```java
public Dependency walk(Dependency dependency)
```

Walks the given `Dependency` tree, merging duplicate children into their siblings
and removing duplicated entries. After this method returns, the tree will contain no
duplicate nodes at any level; instead, their children will have been merged into the
remaining occurrence.

### Example Usage
<pre>`DependencyTreeWalker walker = new DependencyTreeWalker();
  Dependency a = Dependency.create("A");
  a.addChild("B")
   .addChild("C")
   .child("C")
   .addChildren("D", "E").addChild("B");
  // Before walk: A[B, C[D, E, B]]
  walker.walk(a);
  // After walk:  A[C[D, E, B]]
`</pre>

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
