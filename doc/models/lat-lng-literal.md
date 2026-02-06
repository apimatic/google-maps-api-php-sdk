
# Lat Lng Literal

An object describing a specific location with Latitude and Longitude in decimal degrees.

*This model accepts additional fields of type array.*

## Structure

`LatLngLiteral`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `lat` | `float` | Required | Latitude in decimal degrees | getLat(): float | setLat(float lat): void |
| `lng` | `float` | Required | Longitude in decimal degrees | getLng(): float | setLng(float lng): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "lat": 174.02,
  "lng": 6.56,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

