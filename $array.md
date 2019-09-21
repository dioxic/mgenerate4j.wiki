Creates an array of values. Each new element is evaluated separately.

#### Options

| Argument | Required | Description |
| -------- | -------- | -------- |
| of | true | sdfsf |
| number | false | sdfsf |

- `of` (required) Defines an element of the array. Operators are evaluated separately for each element.
- `number` (optional) Number of elements. Default `0`.

> **Example**
>
> ```
> {"countries": {"$array": {"of": {"$country": {"full": true}}, "number": 3}}}
> ```
>
> Creates an array of 3 countries, e.g. `{"countries":["Czech Republic","Ireland","Argentina"]}`