***ADVANCED TOPIC***
---

## What is a Data Supplier?
A data supplier is a Spring bean that supplies input for test steps, usually retrieved from a data source (could be a database, a text file or other source of information), [Data-Driven](https://www.softwaretestinghelp.com/data-driven-testing/) testing.

The interface is:

```java
public interface DataSupplier<T>  {
    public Stream<Supplier<T>> supplyResults();
}
```

An implementor will mark a Service Bean class with this interface, and provide a List of suppliers that will be supplied to the method (Test Step) for _one execution per supplier provided_

## Examples and discussion of usage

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
The above class provides the test step method a stream of Suppliers. The test step method will execute sequentially for every element in the stream with input to the method 
```java
Supplier<String> myString
```