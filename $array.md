Creates an array of values. Each new element is evaluated separately.

#### Options

| Argument | Optionality | Type | Default | Description |
| -------- | -------- | -------- | -------- |-------- |
| of | required | Any | N/A | Defines an element of the array. Operators are evaluated separately for each element. |
| number | optional | Integer | 5 | Number of elements. |

- `of` (required) Defines an element of the array. Operators are evaluated separately for each element.
- `number` (optional) Number of elements. Default `0`.

> **Example**
>
> ```
> {"countries": {"$array": {"of": {"$country": {"full": true}}, "number": 3}}}
> ```
>
> Creates an array of 3 countries, e.g. `{"countries":["Czech Republic","Ireland","Argentina"]}`