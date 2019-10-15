***ADVANCED TOPIC***
---

## What is a Data Provider?

A data provider is a Spring bean that provides input for test steps, usually retrieved from a data source (could be a database, a text file or other source of information), for (Data-driven)[https://www.softwaretestinghelp.com/data-driven-testing/] testing.

The interface is:

```java
public interface DataProvider<T> {
    <Τ> List<T> provideTestData();
}
```

An implementor will mark a Service Bean class with this interface, and provide a List of objects that will be supplied to the method (Test Step) for _one execution per object provided_

## Examples and discussion of usage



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
The Spring Bean shown above provides the test step method a list of Data objects.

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