For Cross-browser testing, Anax provides a maven module to use utilizing Saucelabs.

## Cross-browser Examples and discussion of usage

In order to use the Cross-browser maven module the following should be included to the test module pom.xml
```xml
<dependency>
    <groupId>org.anax.framework</groupId>
    <artifactId>anax-saucelabs</artifactId>
    <version>${project.version}</version>
</dependency>
```
In order to use the saucelabs service the following params should be set to application.properties file
* sauce.lab.host default is ondemand.eu-central-1.saucelabs.com
* sauce.lab.port default is 80
* sauce.lab.key No default value
* sauce.lab.username No default value
* sauce.lab.browser defaults is Chrome
* sauce.lab.browser.version default is 76
* sauce.lab.browser.version default is macOS 10.13
* anax.target.url default is http://www.google.com