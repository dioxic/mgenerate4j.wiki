You can create your own operators with ease.

1. Import mgenerate4j into your project
2. Create a new class that extends the `AbstractOperator` class
3. Annotate the class with the `@Operator` property
4. Implement the abstract method `resolveInternal()`
5. Add the operator package to the Operator factory

### Basic Example
##### Operator Class

```java
@Operator
public class Hello extends AbstractOperator<String> {

    @Override
    public String resolveInternal() {
      return "hello world!"
    }
}
```
##### Main Class
```java
public class Main {
    static {
        // add operators
        OperatorFactory.addBuilders("com.example");
    }
}
```

##### Template
```json
{ "greeting": "$hello" }
```

##### Output
```json
{ "greeting": "hello world" }
```