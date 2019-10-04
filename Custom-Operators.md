If the out-of-the-box operators don't meet your needs, you can create your own.

## Setup

mgenerate4j uses compile-time annotation processing so you will need to enable this.

#### Maven
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <annotationProcessorPaths>
                    <path>
                        <groupId>uk.dioxic.mgenerate</groupId>
                        <artifactId>mgenerate-apt</artifactId>
                        <version>0.0.5</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

#### Gradle
```groovy
dependencies {
    annotationProcessor 'uk.dioxic.mgenerate:mgenerate-apt:0.0.5'
    compile 'uk.dioxic.mgenerate:mgenerate-core:0.0.5'
}
```

## Creating an Operator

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
***
We can pass another operator into our `customGreeting` property and this will work fine, however, in this mode, the input operator will be hydrated only once. So, every document generated will have the same value.

##### Template
```json
{ "greeting": { "$greet": "hello #{address.city}!" } }
```

##### Output
```json
{ "greeting": "hello London!" }
{ "greeting": "hello London!" }
{ "greeting": "hello London!" }
```
***
If we want the input operator to be resolved separately for every generated document then we need the input variable to be a `Resolvable` type and resolve it in our `resolveInternal` method.

##### Operator Class

```java
@Operator
public class Greet extends AbstractOperator<String> {

    @OperatorProperty(required = true)
    Resolvable<String> customGreeting;

    @Override
    public String resolveInternal() {
      return customGreeting.resolve();
    }
}
```

##### Template
```json
{ "greeting": { "$greet": "hello #{address.city}!" } }
```

##### Output
```json
{ "greeting": "hello London!" }
{ "greeting": "hello New York!" }
{ "greeting": "hello Madrid!" }
```

### Default Values

We can set defaults for our operator properties. If we are using `Resolvable` types then we need to wrap the values using the `Wrapper` helper.

##### Operator Class

```java
@Operator
public class Greet extends AbstractOperator<String> {

    @OperatorProperty
    String part1 = "hello";

    private Resolvable<String> part2 = Wrapper.wrap("Paris");

    @OperatorProperty
    void setPart2(String part2) {
      this.part2 = part2;
    }

    @Override
    public String resolveInternal() {
      return part1 + " " + part2.resolve();
    }
}
```
##### Template
```json
{
    "greeting": {
        "$greet": {
            "part2": "$city"
        }
    }
}
```

##### Output
```json
{ "greeting": "hello London!" }
{ "greeting": "hello Madrid!" }
```