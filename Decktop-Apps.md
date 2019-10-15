For desktop apps, Anax provides a maven module for testing using [Winium](https://github.com/2gis/Winium).

## Chrome Examples and discussion of usage

In order to use the Winium maven module the following should be included to the test module pom.xml
```xml
<dependency>
    <groupId>org.anax.framework</groupId>
    <artifactId>anax-winium</artifactId>
    <version>${project.version}</version>
</dependency>
```