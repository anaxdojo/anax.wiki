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
* Int ordering is used to provide the execution sequence for the test step. The default value is 0
* String description is used to provide a description for the step that is reflected at the Allure report
* Boolean skip is used to skip the test step execution
* String dataprovider is a class used to supply data to the test step
Example:
```java
@Service
public class TestGoogle1DataProvider<TestDataObj> implements DataProvider {
    @Override
    public List<TestDataObj> provideTestData() {
        return (List<TestDataObj>) Arrays.asList(org.anax.framework.examples.demotestapp.tests.TestDataObj.builder()
                .name("George")
                .age(46)
                .birthday(new Date()).build(),
                org.anax.framework.examples.demotestapp.tests.TestDataObj.builder()
                        .name("validationTests")
                        .age(42)
                        .birthday(new Date()).build()
                );
    }
}
```
The above class provides to the test step method a list of TestDataObj. The test step method will execute sequencial for every element in the list with input to the method ```TestDataObj myDataObj```  
* String datasupplier is used to supply data to the test step
Example:
```java
@AnaxTestStep(ordering = 7, datasupplier="testGoogle1DataSupplier")
public void test_step7(Supplier<String> myString){
    log.info("Class1: Test step6");
    System.out.println(myString.get());
}

@Service
public class TestGoogle1DataSupplier implements DataSupplier {
    @Override
    public Stream<Supplier> supplyResults() {
        return Stream.of(
                () -> {

                    return "Hello";
                },
                () -> {
                    return "World";
                }
        );
    }
}
```
The above class provides to the test step method a stream of Suppliers. The test step method will execute sequencial for every element in the stream with input to the method ```Supplier<String> myString```