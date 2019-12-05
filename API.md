For API-based testing, Anax provides a maven module. In this mode, Anax does not fire up any browsers and video capturing is not provided. Anax is Springboot based thus all REST libraries are available to implement the API tests.

## API Examples and discussion of usage

In order to use the API maven module the following should be included to the test module pom.xml
```xml
<dependency>
    <groupId>org.anax.framework</groupId>
    <artifactId>anax-plain</artifactId>
    <version>${project.version}</version>
</dependency>
```
Use Spring Rest Client (restTemplate) for http requests, by injecting this the class
```java
@Autowired
protected RestTemplate restTemplate;
```
Disable screenshot and video functionality, since there is no browser to capture, by adding the following values in your 'application.properties'
```java
enable.screenshot = false
enable.video = false

```
