Increments the `input` value by the `step` argument.

**Aliases:** `$inc`, `$increment`

### Options

- `input` (required) Input value. Must be numeric.
- `step` (optional) Value to increment by. Default `1`.

### Example

#### Template
```json
{
    "number": "$number",
    "numberPlus2": {
        "$inc": {
            "input": "${number}",
            "step": 2
        }
    }
}
```
#### Output
```json
{
    "number": 100,
    "numberPlus2": 102
}
```