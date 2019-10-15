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
* ordering is used to provide the execution sequence for the test steps. The default value is 0 which means that the steps are unordered or physically ordered as they are discovered.
* description is used to provide a description for the step that is reflected at the Report engine (we propose that Allure Report module is included for reporting)
* skip is used to skip the test step execution; if skip=true, the step will not be executed.
* dataprovider is a Service class (Spring bean) that implements the DataProvider interface (see [Data Provider](https://github.com/thanosa75/anax/wiki/Data-Provider)
* datasupplier is a Service class (Spring bean) that implements the DataSupplier interface (see [Data Supplier](https://github.com/thanosa75/anax/wiki/Data-Supplier)

Example:
```java
@Service
public class TestGoogle1DataProvider<Data> implements DataProvider {
    @Override
    public List<Data> provideTestData() {
        return (List<Data>) Arrays.asList(Data.builder()
                .name("George")
                .age(46)
                .birthday(new Date()).build(),
                Data.builder()
                .name("validationTests")
                .age(42)
                .birthday(new Date()).build()
                );
    }
}
```
The Spring Bean shown above provides the test step method a list of Data objects. The concept of DataProvider and DataSupplier is discussed in detail in the relevant pages. 