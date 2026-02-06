
# Directions Transit Agency

*This model accepts additional fields of type array.*

## Structure

`DirectionsTransitAgency`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | The name of this transit agency. | getName(): ?string | setName(?string name): void |
| `phone` | `?string` | Optional | The transit agency's phone number. | getPhone(): ?string | setPhone(?string phone): void |
| `url` | `?string` | Optional | The transit agency's URL. | getUrl(): ?string | setUrl(?string url): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "name4",
  "phone": "phone4",
  "url": "url8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

