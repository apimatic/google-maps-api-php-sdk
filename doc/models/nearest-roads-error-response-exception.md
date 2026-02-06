
# Nearest Roads Error Response Exception

*This model accepts additional fields of type array.*

## Structure

`NearestRoadsErrorResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `error` | [`?NearestRoadsError`](../../doc/models/nearest-roads-error.md) | Optional | - | getError(): ?NearestRoadsError | setError(?NearestRoadsError error): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "error": {
    "code": 238.32,
    "message": "message4",
    "status": "status6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

