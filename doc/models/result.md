
# Result

*This model accepts additional fields of type array.*

## Structure

`Result`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `elevation` | `?float` | Optional | - | getElevation(): ?float | setElevation(?float elevation): void |
| `resolution` | `?float` | Optional | - | getResolution(): ?float | setResolution(?float resolution): void |
| `location` | [`?LatLngLiteral`](../../doc/models/lat-lng-literal.md) | Optional | An object describing a specific location with Latitude and Longitude in decimal degrees. | getLocation(): ?LatLngLiteral | setLocation(?LatLngLiteral location): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "elevation": 143.32,
  "resolution": 45.26,
  "location": {
    "lat": 205.22,
    "lng": 218.24,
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

