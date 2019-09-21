Returns a random BSON Timestamp.

### Options

- `t` (optional) Seconds since epoch. Default random.
- `i` (optional) Increment value. Default random.

### Example

#### Template
```json
{ "ts": { "$ts": { "t": "$int", "i": 20 } } }
```
#### Output
```json
{ "ts": { "$timestamp": { "t": 51254, "i": 20 } } }
```