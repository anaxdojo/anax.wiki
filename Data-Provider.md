**ADVANCED TOPIC**


The test step method will execute sequentially for every element in the list with input to the method ```TestDataObj myDataObj```  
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
The above class provides the test step method a stream of Suppliers. The test step method will execute sequentially for every element in the stream with input to the method ```Supplier<String> myString```