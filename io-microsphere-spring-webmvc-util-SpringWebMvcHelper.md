# SpringWebMvcHelper

**Type:** `Class` | **Module:** `microsphere-spring-webmvc` | **Package:** `io.microsphere.spring.webmvc.util` | **Since:** `1.0.0`

> **Source:** [`microsphere-spring-webmvc/src/main/java/io/microsphere/spring/webmvc/util/SpringWebMvcHelper.java`](https://github.com/microsphere-projects/microsphere-spring/blob/main/microsphere-spring-webmvc/src/main/java/io/microsphere/spring/webmvc/util/SpringWebMvcHelper.java)

## Overview

`SpringWebHelper` for Spring WebMVC

### Declaration

```java
public class SpringWebMvcHelper implements SpringWebHelper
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

### Method Examples

#### `getMethod`

```java
SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(httpServletRequest, httpServletResponse);
  String method = helper.getMethod(webRequest); // e.g. "GET"
```

#### `setHeader`

```java
SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  helper.setHeader(webRequest, "Content-Type", "application/json");
```

#### `addHeader`

```java
SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  helper.addHeader(webRequest, "Accept", "text/html", "application/json");
```

#### `getCookieValue`

```java
SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  String sessionId = helper.getCookieValue(webRequest, "JSESSIONID");
```

#### `addCookie`

```java
SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  helper.addCookie(webRequest, "session", "abc123");
```

#### `getBestMatchingHandler`

```java
SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  Object handler = helper.getBestMatchingHandler(webRequest);
```

#### `getPathWithinHandlerMapping`

```java
SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  String path = helper.getPathWithinHandlerMapping(webRequest); // e.g. "/users/123"
```

#### `getBestMatchingPattern`

```java
SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  String pattern = helper.getBestMatchingPattern(webRequest); // e.g. "/users/{id}"
```

#### `getProducibleMediaTypes`

```java
SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  // For a request matching "/users/{id}", returns {"id": "123"}
  Map<String, String> vars = helper.getUriTemplateVariables(webRequest);
```

```java
SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  // For a request like "/users;color=red;size=10"
  Map<String, MultiValueMap<String, String>> matrix = helper.getMatrixVariables(webRequest);
```

```java
SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  Set<MediaType> mediaTypes = helper.getProducibleMediaTypes(webRequest);
```

#### `getType`

```java
SpringWebMvcHelper helper = new SpringWebMvcHelper();
  SpringWebType type = helper.getType(); // returns SpringWebType.WEB_MVC
```

## Usage

### Maven Dependency

Add the following dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>io.github.microsphere-projects</groupId>
    <artifactId>microsphere-spring-webmvc</artifactId>
    <version>${microsphere-spring.version}</version>
</dependency>
```

> **Tip:** Use the BOM (`microsphere-spring-dependencies`) for consistent version management. See the [Getting Started](https://github.com/microsphere-projects/microsphere-spring#getting-started) guide.

### Import

```java
import io.microsphere.spring.webmvc.util.SpringWebMvcHelper;
```

## API Reference

### Public Methods

| Method | Description |
|--------|-------------|
| `getMethod` | Gets the HTTP method from the given `NativeWebRequest`. First checks for a method |
| `setHeader` | Sets a response header on the underlying `HttpServletResponse`. |
| `addHeader` | Adds one or more values to a response header on the underlying `HttpServletResponse`. |
| `getCookieValue` | Gets the value of a cookie with the specified name from the underlying `HttpServletRequest`. |
| `addCookie` | Adds a cookie with the specified name and value to the underlying `HttpServletResponse`. |
| `getBestMatchingHandler` | Gets the best matching handler from the request attributes, as resolved by Spring MVC's |
| `getPathWithinHandlerMapping` | Gets the path within the handler mapping from the request attributes. |
| `getBestMatchingPattern` | Gets the best matching URL pattern from the request attributes, as resolved by Spring MVC's |
| `getProducibleMediaTypes` | Gets the URI template variables from the request attributes, as resolved by Spring MVC's |
| `getType` | Returns the `SpringWebType` indicating this helper is for Spring Web MVC. |

### Method Details

#### `getMethod`

```java
public String getMethod(NativeWebRequest request)
```

Gets the HTTP method from the given `NativeWebRequest`. First checks for a method
override header, then falls back to the actual servlet request method.

### Example Usage
<pre>`SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(httpServletRequest, httpServletResponse);
  String method = helper.getMethod(webRequest); // e.g. "GET"
`</pre>

#### `setHeader`

```java
public void setHeader(NativeWebRequest request, String headerName, String headerValue)
```

Sets a response header on the underlying `HttpServletResponse`.
If the header already exists, its value is replaced.

### Example Usage
<pre>`SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  helper.setHeader(webRequest, "Content-Type", "application/json");
`</pre>

#### `addHeader`

```java
public void addHeader(NativeWebRequest request, String headerName, String... headerValues)
```

Adds one or more values to a response header on the underlying `HttpServletResponse`.
Unlike `#setHeader`, this appends values rather than replacing existing ones.

### Example Usage
<pre>`SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  helper.addHeader(webRequest, "Accept", "text/html", "application/json");
`</pre>

#### `getCookieValue`

```java
public String getCookieValue(NativeWebRequest request, String cookieName)
```

Gets the value of a cookie with the specified name from the underlying `HttpServletRequest`.

### Example Usage
<pre>`SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  String sessionId = helper.getCookieValue(webRequest, "JSESSIONID");
`</pre>

#### `addCookie`

```java
public void addCookie(NativeWebRequest request, String cookieName, String cookieValue)
```

Adds a cookie with the specified name and value to the underlying `HttpServletResponse`.
The cookie is created with `secure` and `httpOnly` flags enabled.

### Example Usage
<pre>`SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  helper.addCookie(webRequest, "session", "abc123");
`</pre>

#### `getBestMatchingHandler`

```java
public Object getBestMatchingHandler(NativeWebRequest request)
```

Gets the best matching handler from the request attributes, as resolved by Spring MVC's
`HandlerMapping`.

### Example Usage
<pre>`SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  Object handler = helper.getBestMatchingHandler(webRequest);
`</pre>

#### `getPathWithinHandlerMapping`

```java
public String getPathWithinHandlerMapping(NativeWebRequest request)
```

Gets the path within the handler mapping from the request attributes.

### Example Usage
<pre>`SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  String path = helper.getPathWithinHandlerMapping(webRequest); // e.g. "/users/123"
`</pre>

#### `getBestMatchingPattern`

```java
public String getBestMatchingPattern(NativeWebRequest request)
```

Gets the best matching URL pattern from the request attributes, as resolved by Spring MVC's
`HandlerMapping`.

### Example Usage
<pre>`SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  String pattern = helper.getBestMatchingPattern(webRequest); // e.g. "/users/{id`"
}</pre>

#### `getProducibleMediaTypes`

```java
public Set<MediaType> getProducibleMediaTypes(NativeWebRequest request)
```

Gets the URI template variables from the request attributes, as resolved by Spring MVC's
`HandlerMapping`.

### Example Usage
<pre>`SpringWebMvcHelper helper = new SpringWebMvcHelper();
  ServletWebRequest webRequest = new ServletWebRequest(request, response);
  // For a request matching "/users/{id`", returns {"id": "123"}
  Map vars = helper.getUriTemplateVariables(webRequest);
}</pre>

#### `getType`

```java
public SpringWebType getType()
```

Returns the `SpringWebType` indicating this helper is for Spring Web MVC.

### Example Usage
<pre>`SpringWebMvcHelper helper = new SpringWebMvcHelper();
  SpringWebType type = helper.getType(); // returns SpringWebType.WEB_MVC
`</pre>

## See Also

- `SpringWebHelper`

---

*This documentation was auto-generated from the source code of [microsphere-spring](https://github.com/microsphere-projects/microsphere-spring).*
