
# Directions Transit Line

*This model accepts additional fields of type array.*

## Structure

`DirectionsTransitLine`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `agencies` | [`DirectionsTransitAgency[]`](../../doc/models/directions-transit-agency.md) | Required | The transit agency (or agencies) that operates this transit line. | getAgencies(): array | setAgencies(array agencies): void |
| `color` | `?string` | Optional | The color commonly used in signage for this line. | getColor(): ?string | setColor(?string color): void |
| `name` | `string` | Required | The full name of this transit line, e.g. "8 Avenue Local". | getName(): string | setName(string name): void |
| `shortName` | `?string` | Optional | The short name of this transit line. This will normally be a line number, such as "M7" or "355". | getShortName(): ?string | setShortName(?string shortName): void |
| `textColor` | `?string` | Optional | The color commonly used in signage for this line. | getTextColor(): ?string | setTextColor(?string textColor): void |
| `url` | `?string` | Optional | Contains the URL for this transit line as provided by the transit agency. | getUrl(): ?string | setUrl(?string url): void |
| `icon` | `?string` | Optional | Contains the URL for the icon associated with this line. | getIcon(): ?string | setIcon(?string icon): void |
| `vehicle` | [`?DirectionsTransitVehicle`](../../doc/models/directions-transit-vehicle.md) | Optional | - | getVehicle(): ?DirectionsTransitVehicle | setVehicle(?DirectionsTransitVehicle vehicle): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "agencies": [
    {
      "name": "name8",
      "phone": "phone2",
      "url": "url2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "color": "#ce8e00",
  "name": "name0",
  "text_color": "#121212",
  "short_name": "short_name8",
  "url": "url4",
  "icon": "icon2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

