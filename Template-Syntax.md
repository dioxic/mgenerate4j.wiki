The template must be valid [extended JSON](https://github.com/mongodb/specifications/blob/master/source/extended-json.rst) but it's ok to omit quotes around keys.

The following templates are equivalent:

```
{"name": "$name"}
{name: "$name"}
```

### Operators

Operators are functions which generate particular data. They are denoted by a `$` prefix and can be used in
various formats. Operators can have input arguments that allow modification of their output. Sometimes these are
mandatory, sometimes default values exist.

#### String format

```json
{ "key": "$operator" }
```

#### Short object format

```json
{ "key": { "$operator": <primary or required option> } }
```

#### Full object format

```json
{ "key": { "$operator": { <additional options> } } }
```

Most operators have sensible default values that are used for their string format.

Example: `$character`

```json
{"char": "$character"}
```

```json
{"char":"A"}
{"char":"b"}
{"char":"5"}
```

For multiple arguments, the full object format must be used:

```json
{"char": { "$character" : { "alpha": true, "casing": "upper" } } }
```

```json
{"char":"M"}
{"char":"O"}
{"char":"N"}
{"char":"G"}
{"char":"O"}
```

Where arguments are marked as `primary` or `required`, the short object format can be used:

```json
{"char": { "$character" : "MDB40" } }
```

```json
{"char":"M"}
{"char":"4"}
{"char":"D"}
{"char":"B"}
{"char":"0"}
```

For the character operator, the `primary` argument defines the pool of characters which can be selected from. 

See the definition of the operator for its default values.

### Combining Operators

Operators can be combined, where the result of one operator is passed in as
an option to another operator.

Example: Here we pass in a random number between 0 and 5 to the `number` option
of the `$array` operator to generate variable-length arrays.

```json
{ "ip_addresses": {"$array": {"of": "$ip", "number": {"$integer": {"min": 0, "max": 5}}}}}
```

```json
{"ip_addresses":["166.182.72.83","127.94.56.191","236.79.131.157","94.66.121.242"]}
{"ip_addresses":["48.227.145.186","160.173.45.84","24.86.124.235"]}
{"ip_addresses":[]}
{"ip_addresses":["21.45.212.198"]}
{"ip_addresses":["199.209.162.241"]}