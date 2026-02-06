
# Latitude Longitude Literal

An object describing a specific location with Latitude and Longitude in decimal degrees.

*This model accepts additional fields of type array.*

## Structure

`LatitudeLongitudeLiteral`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `latitude` | `float` | Required | Latitude in decimal degrees | getLatitude(): float | setLatitude(float latitude): void |
| `longitude` | `float` | Required | Longitude in decimal degrees | getLongitude(): float | setLongitude(float longitude): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "latitude": 92.4,
  "longitude": 161.4,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

