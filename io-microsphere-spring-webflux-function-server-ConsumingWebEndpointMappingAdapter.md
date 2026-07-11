# ConsumingWebEndpointMappingAdapter

**Type:** `Class` | **Module:** `microsphere-spring-webflux` | **Package:** `io.microsphere.spring.webflux.function.server` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-webflux/src/main/java/io/microsphere/spring/webflux/function/server/ConsumingWebEndpointMappingAdapter.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-webflux/src/main/java/io/microsphere/spring/webflux/function/server/ConsumingWebEndpointMappingAdapter.java)

## Overview

The adapter class of `RequestPredicateVisitorAdapter` and `RouterFunctionVisitorAdapter` to consume the
`WebEndpointMapping WebEndpointMappings` generated during the visiting process.



This class is designed to traverse Spring WebFlux router functions and their associated request predicates,
collecting metadata about web endpoints. It implements both visitor interfaces to capture information such as
HTTP methods, path patterns, headers, and query parameters.

### Example Usage
<pre>`// Create a consumer to handle the generated WebEndpointMappings
Consumer mappingConsumer = mapping -> {
    System.out.println("Endpoint: " + mapping.getEndpoint());
    System.out.println("Patterns: " + Arrays.toString(mapping.getPatterns()));
    System.out.println("Methods: " + Arrays.toString(mapping.getMethods()));
`;

// Create the adapter
ConsumingWebEndpointMappingAdapter adapter = new ConsumingWebEndpointMappingAdapter(mappingConsumer);

// Visit a router function to collect endpoint mappings
RouterFunction routerFunction = ...; // your router function
routerFunction.accept(adapter);
}</pre>

### Declaration

```java
public class ConsumingWebEndpointMappingAdapter implements RequestPredicateVisitorAdapter, RouterFunctionVisitorAdapter
```

**Author:** Mercy

## Version Information

- **Introduced in:** `1.0.0`
- **Current Project Version:** `0.2.36-SNAPSHOT`

## Version Compatibility

This component is tested and compatible with the following Java versions:

| Java Version | Status |
|:---:|:---:|
| Java 17 | ✅ Compatible |
| Java 21 | ✅ Compatible |
| Java 25 | ✅ Compatible |

## Examples

```java
// Create a consumer to handle the generated WebEndpointMappings
Consumer<WebEndpointMapping> mappingConsumer = mapping -> {
    System.out.println("Endpoint: " + mapping.getEndpoint());
    System.out.println("Patterns: " + Arrays.toString(mapping.getPatterns()));
    System.out.println("Methods: " + Arrays.toString(mapping.getMethods()));
};

// Create the adapter
ConsumingWebEndpointMappingAdapter adapter = new ConsumingWebEndpointMappingAdapter(mappingConsumer);

// Visit a router function to collect endpoint mappings
RouterFunction<?> routerFunction = ...; // your router function
routerFunction.accept(adapter);
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-webflux</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.webflux.function.server.ConsumingWebEndpointMappingAdapter;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `method` |  |
| `path` |  |
| `header` |  |
| `queryParam` |  |
| `startNested` |  |
| `endNested` |  |
| `route` |  |

## See Also

- `RequestPredicateVisitorAdapter`
- `RouterFunctionVisitorAdapter`
- `WebEndpointMapping`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
