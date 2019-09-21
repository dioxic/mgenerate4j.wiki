Creates an array of values. Each element is evaluated separately.

#### Options

- `of` (required) Defines an element of the array. Operators are evaluated separately for each element.
- `number` (optional) Number of elements. Default `5`.

#### Example

```json
{ "countries": { "$array": {"of": "$country"}, "number": 3 } }
```

```json
{ "countries": ["Czech Republic", "Ireland", "Argentina"] }
```