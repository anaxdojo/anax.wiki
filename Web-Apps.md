For web-based apps, Anax provides two maven modules for testing using Chrome and Firefox.

## Chrome Examples and discussion of usage
In order to use Chrome as the browser for testing, the [Chromedriver](https://chromedriver.chromium.org) should be installed with the appropriate version according to the browser version.

In order to use the Chrome maven module the following should be included to the test module pom.xml
```xml
<dependency>
    <groupId>org.anax.framework</groupId>
    <artifactId>anax-chrome</artifactId>
    <version>${project.version}</version>
</dependency>
```

## Firefox Examples and discussion of usage
In order to use Firefox as the browser for testing, the [Geckodriver](https://github.com/mozilla/geckodriver) should be installed with the appropriate version according to the browser version.

In order to use the Firefox maven module the following should be included to the test module pom.xml
```xml
<dependency>
    <groupId>org.anax.framework</groupId>
    <artifactId>anax-firefox</artifactId>
    <version>${project.version}</version>
</dependency>
```