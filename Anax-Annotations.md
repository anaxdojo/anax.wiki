# ANNOTATIONS
## @AnaxBeforeTest

## @AnaxTest
## @AnaxAfterTest
## @AnaxPreCondition
## @AnaxPostCondition
## @AnaxTestStep
This annotation is used to specify a method that constitutes a step within a test execution.

Example: 
```java
@AnaxTestStep(descriptions = "testing step 6", ordering = 6, dataprovider="testGoogle1DataProvider")
public void test_step6(TestDataObj myDataObj){
   log.info("Class1: Test step6");
   System.out.println(myDataObj.name);
}
```

Parameters
The parameters are supplied to the annotation separated by comma. 
Int ordering
The parameter is used to provide the ordering for the test step the default value is 0
String description
The parameter is used to provide a description for the step that is reflected to Allure report
Boolean skip
This parameter is used to skip the test step
String dataprovider
This parameter is used to provide a set of data repeat the step execution  
String datasupplier
This parameter is used to provide a set of data repeat the step execution



