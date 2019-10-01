You can create your own operators with ease.

Operator classes must:
* implement the `Resolvable` interface or extend the `AbstractOperator` class
* be annotated with `@Operator`

The annotation processor will automatically create a builder class for your operator at compile-time in the same package.

You then add the builder to the `OperatorFactory` by either giving it the builder class or it's package signature.

By default, the operator name will be the same as the class name but this can be modified by specifying the value attribute on the `@Operator` annotation.

## Basic Implementation
##### Operator Class

```java
@Operator({"hello", "greeting"})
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
{ "greeting": "$hello", "greeting2": "$greeting" }
```

##### Output
```json
{ "greeting": "hello world!", "greeting2": "hello world!" }
```

## Adding Arguments

If you want to pass arguments into your operator you can annotation either a class-level variable or method with the `@OperatorProperty` annotation. These will need to be either package-protected or public.

If the property is required for your operator, set the required attribute on the annotation.

##### Operator Class

```java
@Operator
public class Greet extends AbstractOperator<String> {

    @OperatorProperty(required = true)
    String customGreeting;

    @Override
    public String resolveInternal() {
      return customGreeting;
    }
}
```

##### Template
```json
{ "greeting": { "$greet": "hello!" } }
```

##### Output
```json
{ "greeting": "hello!" }
```