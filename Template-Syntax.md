The template must be valid [extended JSON](https://github.com/mongodb/specifications/blob/master/source/extended-json.rst) but it's ok to omit quotes around keys.

The following templates are equivalent:

```
{ "name": "$name" }
{ name: "$name" }
```

## Operators

Operators are functions which generate particular data. They are denoted by a `$` prefix and can be used in
various formats. Operators can have input arguments that allow modification of their output. Sometimes these are
mandatory, sometimes default values exist. When they exist, default values are vaguely sensible.

#### String format

```json
{ "key": "$operator" }
```

#### Full object format

```
{ "key": { "$operator": { <additional options> } } }
```

#### Short object format
Where arguments are marked as `primary` or `required`, the short object format can be used.
```
{ "key": { "$operator": <primary or required option> } }
```

### Combining Operators

Operators can be combined, where the result of one operator is passed in as
an option to another operator.  
  
Here we pass in a random number between 0 and 5 to the `number` option
of the `$array` operator to generate variable-length arrays.

##### Template
```json
{
    "ip_addresses": {
        "$array": {
            "of": "$ip",
            "number": {
                "$integer": { "min": 0, "max": 5 }
            }
        }
    }
}
```

##### Output
```json
{ "ip_addresses": ["166.182.72.83","127.94.56.191","236.79.131.157","94.66.121.242"] }
{ "ip_addresses": ["48.227.145.186","160.173.45.84","24.86.124.235"] }
{ "ip_addresses": [] }
{ "ip_addresses": ["21.45.212.198"] }
{ "ip_addresses": ["199.209.162.241"] }
```

### Optionality

All operators support optionality by overriding the `isNull` option and providing either a boolean value or a probability between 0 and 1. If this resolves to true, the operator is excluded from the result. There is also an [$optional]($optional) operator to support optionality for constant values.

##### Template
```json
{ "nullValue1": { "$number": { "isNull": true } } }
{ "nullValue2": { "$first": { "isNull": 1 } } }
{ "optionalValue": { "$first": { "isNull": 0.5 } } }
{ "includedValue1": { "$first": { "isNull": 0 } } }
{ "includedValue2": { "$number": { "isNull": false } } }
```
##### Output
```json
{ }
{ }
{ "optionalValue": "Bob" }
{ "includedValue1": "Alice" }
{ "includedValue2": 2399829 }
```

## Placeholders

There are two types of placeholder; document placeholders and faker placeholders. Document placeholders are used when we want to refer to an value in the generated document. Faker placeholders are used when we want to refer to a faker key that is not directly exposed by an operator or when we want to combine multiple faker keys together.

### Document Placeholders

The syntax for document placeholders is `${ <document key> }`

##### Template
```json
{ "firstName": "$first", "lastName": "$last", "fullName": "${firstName} ${lastName}" }
```
##### Output
```json
{"firstName": "Jacques", "lastName": "Strap", "fullName": "Jacques Strap"}
```

***

Dot-notation is supported so we can reference embedded fields.

##### Template
```json
{ "person": { "name": "$first", "age": 26 }, "repeatName": "${person.name}" }
```
##### Output
```json
{"person": {"name": "John", "age": 26}, "repeatName": "John"}
```

***

Or reference array elements (arrays are zero-indexed).

##### Template
```json
{
    "names": ["Shaina", "Callie", "Maximilian", "Mackenzie", "Bob"],
    "element0": "${names.0}",
    "element2": "${names.2}"
}
```
##### Output
```json
{
    "names": ["Shaina", "Callie", "Maximilian", "Mackenzie", "Bob"],
    "element0": "Shaina",
    "element2": "Maximilian"
}
```

***
If the placeholder refers to a field which exists more than once, an array will be returned.

##### Template
```json
{
    "people": [
        { "name": "Shaina" },
        { "name": "Callie" },
        { "name": "Maximilian" }
    ],
    "names": "${people.name}"
}
```
##### Output
```json
{
    "people": [
        { "name": "Shaina" },
        { "name": "Callie" },
        { "name": "Maximilian" }
    ],
    "names": ["Shaina", "Callie", "Maximilian"]
}
```

***
N-depth nesting with mixed array and document references will also work.
##### Template
```json
{
    "people": [
        { "name": "Shaina", "addresses": [ { "city": "$city" }, { "city": "$city" } ] },
        { "name": "Callie", "addresses": { "city": "$city" } },
        { "name": "Maximilian" }
    ],
    "cities": "${people.addresses.city}"
}
```
##### Output
```json
{
    "people": [
        { "name": "Shaina", "addresses": [ { "city": "London" }, { "city": "Cardiff" } ] },
        { "name": "Callie", "addresses": { "city": "New York" } },
        { "name": "Maximilian" }
    ],
    "cities": ["London", "Cardiff", "New York"]
}
```

***
And, of course, document placeholders can be passed to an operator.
##### Template
```json
{
    "scores": [
        { "type": "homework", "score": 54 },
        { "type": "exam", "score": 99 },
        { "type": "coursework", "score": 13 }
    ],
    "topScore": {
        "$max": "${scores.score}"
    }
}
```
##### Output
```json
{
    "scores": [
        { "type": "homework", "score": 54 },
        { "type": "exam", "score": 99 },
        { "type": "coursework", "score": 13 }
    ],
    "topScore": 99
}
```

### Faker Placeholders

The syntax for document placeholders is `#{ <faker key> }`.

Faker keys can be found in the [faker library resources](https://github.com/dioxic/faker4j/tree/master/src/main/resources/locale).

##### Template
```json
{ "email": "#{name.first_name}.#{name.last_name}@github.com" }
```
##### Output
```json
{"email": "Seymour.Butz@github.com"}
```