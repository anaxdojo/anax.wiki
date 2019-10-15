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