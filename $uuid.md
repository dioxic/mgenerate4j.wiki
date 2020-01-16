Returns a random UUID.

### Options

- `asString` (optional) Return the uuid in a string representation if true

### Example

#### Template
```json
{ "uuid": "$uuid" }
{ "stringUuid": { "$uuid": true } }
```
#### Output
```json
{ "uuid": { "$binary": { "base64": "LkYPJF2By38k2KfYBdwIhQ==", "subType": "04" } } }
{ "stringUuid": "606340f0-fceb-419b-91c5-fdf192d08fad" }
```