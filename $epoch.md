Returns the year from the input date.

### Options

- `date` (optional) Input date. Defaults to now.
- `unit` (optional) ChronoUnit to for epoch (e.g `MILLIS`, `SECONDS`, `MINUTES`). Defaults to `MILLIS`.

### Example

#### Template
```json
{
    "someDate": "$dt",
    "epoch": {
        "$epoch": {
            "date": "${someDate}",
            "unit": "SECONDS"
        }
    }
}
```
#### Output
```json
{ "someDate": { "$date": "2016-04-01T15:06:49.393Z" }, "epoch": 1569089818 }
```