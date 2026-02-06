
# Snap to Roads Response

*This model accepts additional fields of type array.*

## Structure

`SnapToRoadsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `snappedPoints` | [`?(SnappedPoint[])`](../../doc/models/snapped-point.md) | Optional | An array of snapped points. | getSnappedPoints(): ?array | setSnappedPoints(?array snappedPoints): void |
| `warningMessage` | `?string` | Optional | A string containing a user-visible warning. | getWarningMessage(): ?string | setWarningMessage(?string warningMessage): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "snappedPoints": [
    {
      "location": {
        "latitude": 194.62,
        "longitude": 59.18,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "originalIndex": 33.24,
      "placeId": "placeId0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "warningMessage": "warningMessage8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

