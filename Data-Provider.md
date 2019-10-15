***ADVANCED TOPIC***
---

## What is a Data Provider?

A data provider is a Spring bean that provides input for test steps, usually retrieved from a data source (could be a database, a text file or other source of information), [Data-Driven](https://www.softwaretestinghelp.com/data-driven-testing/) testing.

The interface is:

```java
public interface DataProvider<T> {
    <Τ> List<T> provideTestData();
}
```

An implementor will mark a Service Bean class with this interface, and provide a list of objects that will be supplied to the method (Test Step) for _one execution per object provided_

## Examples and discussion of usage

Example:
```java
@AnaxTestStep(ordering = 6, dataprovider="testGoogle1DataProvider")
public void test_step6(Data myDataObj){
    log.info("Class1: Test step6");
    System.out.println(Data.name);
}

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

The test step method will execute sequentially for every element in the list with input to the method 
```java
Data myDataObj
```