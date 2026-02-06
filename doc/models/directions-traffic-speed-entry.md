
# Directions Traffic Speed Entry

*This model accepts additional fields of type array.*

## Structure

`DirectionsTrafficSpeedEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `speedCategory` | `string` | Required | The current traffic/speed conditions on this portion of a path. | getSpeedCategory(): string | setSpeedCategory(string speedCategory): void |
| `offsetMeters` | `float` | Required | The offset along the path (in meters) up to which this speed category is valid. | getOffsetMeters(): float | setOffsetMeters(float offsetMeters): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "speed_category": "speed_category6",
  "offset_meters": 251.06,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

