# Anax - Zephyr (ZAPI) Plugin
Include this plugin in order to programmatically update the status of your TCs on Jira via Zephyr API (ZAPI).

## Overview
The plugin copies a Zephyr Test Cycle (mapped by the suite name as configured via the @AnaxTest annotation) under the specified project (application.properties, see below) from the Zephyr 'Unscheduled' folder to a new or existing version and then on completion, updates its TC status (PASS-FAIL-SKIP).

For test cases in Zephyr without test steps, on Fail/Skip status, the screenshot and/or video will be attached to the TC execution, and the description attribute of the @AnaxTestStep of each not-passed test steps will be appended on the comment field of the test case.

Moreover, in the case of TC with steps, the plugin updates the status of each **test step** and attaches screenshot and video on each failed/skipped test step execution, adding the description of each no-passed @AnaxTestStep as a comment to the TC step.

### Matching Test Classes (Anax tests) to JIRA Test Cases
By default, Automated TC(s) are matched on Jira with a Jira Label of each TC and the name of the test class. The parsing rule used is "convert single '_' to space and double '_' to dash '-' and stop at the ANX token". Example:

1. The current test case, e.g. TC_Find__User_in_Search_ResultsANXTestCase.java gets converted to this string: "TC Find-User in Search Results"
2. The resolver tries to find a Test case within the copied cycle that has a label with this text. Only one test case must match the search text on the labels found for a test case. 

To override the behaviour, create a `org.anax.framework.integrations.service.TestCaseToIssueResolver` bean in your project. 

For example lets say: you have automated TC(s) with name like: 'JiraTCxxx_Add_User' and you need to substring the name, keep the TCxxx and find the jira-id via issuKey and not via label(default behavior)

To do so you need:
1. Create a class (bean) that implements the `org.anax.framework.integrations.service.TestCaseToIssueResolver` interface and override the 'resolveTestCaseToIssue' method in that way that substring the tc name and returns only the 'xxx' part.
2. Set key on your project 'application property' file: `jira.search.tc.attribute = issueKey` in order the tc maching to jira - issue to be done via the id of jira issue (xxx).

### Matching Application version to JIRA Test Cycle
By default, the ZAPI plugin will try to find out the version of the application, from the home page `anax.target.url`. This page should have somewhere the version of the app being tested. The following parameters  configure the resolver:

```
#the base url - this is a global Anax configuration property and should point to e.g. the login page.
anax.target.url=
#a CSS selector that resolves to the element containing the text. We apply text() to it.
project.version.selector= 
#the string prefix to REMOVE from the text (e.g. "Version: ")
project.version.prefix.replacement= 
#the string suffix to REMOVE from the text (e.g. "-SNAPSHOT")
project.version.suffix.replacement= 
#the string to add to the final value, optionally, if the versions in Zephyr have something like that. Usually it is a project name. 
jira.project.prefix= 
```
The default behaviour is to find a string such as "Version: 3.5.6-SNAPSHOT" and convert it to "JPROJECT 3.5.6"
Alternatively, the default resolver can be overridden by implementing an `org.anax.framework.integrations.service.AnaxZapiVersionResolver` on your project.

### Matching allure-issues to JIRA TC execution bugs
By default, the ZAPI plugin will try to find any bug that is defined on TC upon @AnaxTestStep with the following allure - annotations:

Supported ones:

```xml
@Issue("https://jira.com/browse/PROJECT-XXX")
```
```xml
@Issues({@Issue("https://jira.com/browse/PROJECT-XXX"),@Issue("https://jira.com/browse/PROJECT-YYY")})
```
```xml
@Link("https://jira.com/browse/PROJECT-XXX")
```
```xml
@Links({@Link("https://jira.com/browse/PROJECT-XXX"),@Link("https://jira.com/browse/PROJECT-YYY")})
```
After the execution, the values of these annotations (issues/links) will be added as bugs on TC execution at the corresponding cycle and version.
Alternatively, the default resolver can be overridden by implementing an `org.anax.framework.integrations.reporting.AnaxIssueAnnotationResolver` on your project.

By default resolver now expect this kind of format on each annotation value:
https://jira.com/browse/PROJECT-XXX
and substring the PROJECT-XXX part.

## How to include the Zephyr reporter

### Maven 
Add the following dependency on your project pox.xml:
```xml
     <dependency>
         <groupId>org.anax.framework.plugins</groupId>
         <artifactId>anax-zapi-reporter</artifactId>
         <version>LATEST</version>
     </dependency>
```

### Maven 
In case you need both allure and zephyr plugin, add the following dependency:
```xml
     <dependency>
         <groupId>org.anax.framework.plugins</groupId>
         <artifactId>anax-allurezapi-reporter</artifactId>
         <version>LATEST</version>
     </dependency>
```


### Gradle

Add the following dependency:

Dependency for zapi to your project:
```gradle
compile 'org.anax.framework.plugins:anax-zapi-reporter:LATEST'
```

Dependency for zapi and allure to your project:
```gradle
compile 'org.anax.framework.plugins:anax-allurezapi-reporter:LATEST'
```

### Configure the following properties on your project application.properties file

A property (default true) can disable ZAPI updates e.g for local tests.
```
zapi.enabled = false
```

A property (default true) can disable ZAPI test-steps updates e.g want only the tc status update.
```
zapi.testSteps.status.update = false
```

Configure the ZAPI REST API url:
```
zapi.url = https://HOST_REQUIRED/rest/zapi/latest/
```

Configure the JIRA REST API url:
```
jira.url = https://HOST_REQUIRED/rest/api/latest
```

Configure the jira username in order to authenticate the api connection:
```gradle
zapi.user = USER
```

Configure the jira password in order to authenticate the api connection:
```gradle
zapi.password = PWD
```

Configure the suite name that ANAX will execute, should be the same name as the cycle on Jira:
```gradle
anax.exec.suite = JIRA_CYCLE_NAME
```

Configure the jira project name:
```gradle
zapi.jira.project = JIRA_PROJECT
```

Configure the pattern for dates used in JIRA (this is dependent on JIRA installation):
```
zapi.dateformatter.pattern=dd/MM/yy
```

Configure the code IDs in JIRA for PASS, FAIL and SKIP states (this is dependent on JIRA installation):
```
zapi.status.pass.code=1
zapi.status.fail.code=2
zapi.status.skip.code=4
```
