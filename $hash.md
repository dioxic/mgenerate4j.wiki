Computes a hash of the input value.

### Options

- `input` (required) The value to hash.
- `output` (optional) The output type: `INT32`, `INT64` or `HEX` (default: `INT32`).
- `algorithm` (optional) The hash algorithm to use: `MD5`, `SHA-1`, `SHA-256` (default: `MD5`).

### Example

#### Template
```json
{ "intHash": { "$hash": "abc" } }
{ "hexHash": { "$hash": { "input": "abc", "output": "HEX" } } }
```
#### Output
```json
{ "intHash": 572197704 }
{ "hexHash": "221b0b48c17df4b0735420dfdac59a5a" }
```