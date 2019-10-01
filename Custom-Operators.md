You can create your own operators with ease.

Operator classes must:
* implement the `Resolvable` interface or extend the `AbstractOperator` class
* be annotated with `@Operator`

The annotation processor will automatically create a builder class for your operator at compile-time in the same package.

You then add the builder to the `OperatorFactory` by either giving it the builder class or it's package signature.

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
        // add single operator builder
        OperatorFactory.addBuilder(HelloBuilder.class);

        // add all operator builders under this package signature
        OperatorFactory.addBuilder("com.example");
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