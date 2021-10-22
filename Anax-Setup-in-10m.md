Table of Contents

1. [Create a parent project](https://github.com/thanosa75/anax/wiki/Anax-Setup-in-10m#create-a-parent-project)
2. [Create a module for the runnable](https://github.com/thanosa75/anax/wiki/Anax-Setup-in-10m#create-a-module-for-the-runnable)
3. [Create a module for the test code](https://github.com/thanosa75/anax/wiki/Anax-Setup-in-10m#create-a-module-for-the-test-code)
4. [Parent Configuration](https://github.com/thanosa75/anax/wiki/Anax-Setup-in-10m#parent-configuration)
5. [Chrome Runnable Configuration](https://github.com/thanosa75/anax/wiki/Anax-Setup-in-10m#chrome-runnable-configuration)
6. [Test Case Configuration](https://github.com/thanosa75/anax/wiki/Anax-Setup-in-10m#test-case-configuration)

The guide for setting up and using Anax will be based on IntelliJ, please feel free to use your preferred IDE.

## Create a parent project
The first step is to create a new project in IntelliJ:

![image](https://user-images.githubusercontent.com/1307607/66841148-e98a2b00-ef71-11e9-822f-c8860e9656af.png)

Select maven and java SDK 

![image](https://user-images.githubusercontent.com/4051561/66997808-d4311000-f0db-11e9-9e53-2eb3468de1d8.png)

Select GroupId, ArtifactId and Version

![image](https://user-images.githubusercontent.com/4051561/66998456-f4ad9a00-f0dc-11e9-8e32-65a9dc572060.png)

Finalize

![image](https://user-images.githubusercontent.com/4051561/66998927-c54b5d00-f0dd-11e9-9a5f-13bfc3635dfd.png)

## Create a module for the runnable
On the newly created project right click and create a new module

![image](https://user-images.githubusercontent.com/4051561/66999046-faf04600-f0dd-11e9-85bd-accbea521a62.png)

As before select maven and the same java sdk as the parent project

![image](https://user-images.githubusercontent.com/4051561/66997808-d4311000-f0db-11e9-9e53-2eb3468de1d8.png)

On the next screen select ArtifactId (GroupId is already filled inherited from the parent project)

![image](https://user-images.githubusercontent.com/4051561/67000047-c1b8d580-f0df-11e9-92af-44863a9fe15e.png)

As before finalize

![image](https://user-images.githubusercontent.com/4051561/67000132-e9a83900-f0df-11e9-957d-1b2f044fbd32.png)

## Create a module for the test code
As in previous steps create a maven module for the test code

![image](https://user-images.githubusercontent.com/4051561/67000342-5ae7ec00-f0e0-11e9-9ab8-973d5376b5e2.png)

Finalize module creation

![image](https://user-images.githubusercontent.com/4051561/67000447-84a11300-f0e0-11e9-8cf3-bccb95c7c078.png)

## Parent Configuration
On the parent project, add Anax repository

```xml
<repositories>
  <repository>
     <id>github</id>
     <name>GitHub Anax</name>
     <url>https://maven.pkg.github.com/anaxdojo/anax</url>
     <releases><enabled>true</enabled></releases>
     <snapshots><enabled>true</enabled></snapshots>
  </repository>
</repositories>
```

## Chrome Runnable Configuration

```xml
<dependencies>
    <dependency>
        <groupId>org.anax.framework</groupId>
        <artifactId>anax-chrome</artifactId>
        <version>${anax.version}</version>
    </dependency>
    <dependency>
        <groupId>org.anax.framework.plugins</groupId>
        <artifactId>anax-allure-reporter</artifactId>
        <version>${anax.version}</version>
    </dependency>
    <dependency>
        <groupId>org.myOrg</groupId>
        <artifactId>chromeTest</artifactId>
        <version>1.0-SNAPSHOT</version>
    </dependency>
</dependencies>
```

## Test Code Configuration

```xml
<dependencies>
    <dependency>
        <groupId>org.anax.framework</groupId>
        <artifactId>anax-core</artifactId>
        <version>${anax.version}</version>
    </dependency>
</dependencies>
```

Create a main class with the following code under the "Runnable configuration" module

```java
@SpringBootApplication(scanBasePackages = {"org.anax.framework","org.myOrg"})
public class MdeUi {
    public static void main(String[] args) {
        SpringApplication.run(MdeUi.class);
    }
}
```

## Test Case Configuration

```xml
<dependencies>
    <dependency>
        <groupId>org.anax.framework</groupId>
        <artifactId>anax-core</artifactId>
        <version>${anax.version}</version>
    </dependency>
</dependencies>
```
Provide access to selenium commands by injecting to the class

```java
@Autowire
protected WebController controller;
```
 
