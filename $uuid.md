Returns a random UUID.

### Options

- `asString` (optional) Return the uuid in a string representation if true

### Example

#### Template
```json
{ "uuid": "$uuid" }
```
#### Output
```json
{ "uuid": { "$binary": { "base64": "LkYPJF2By38k2KfYBdwIhQ==", "subType": "04" } } }
```

#### Template
```json
{ "uuid": { "$uuid": true } }
```
#### Output
```json
{ "uuid": "606340f0-fceb-419b-91c5-fdf192d08fad" }
```