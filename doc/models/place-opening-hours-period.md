
# Place Opening Hours Period

*This model accepts additional fields of type array.*

## Structure

`PlaceOpeningHoursPeriod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `open` | [`PlaceOpeningHoursPeriodDetail`](../../doc/models/place-opening-hours-period-detail.md) | Required | - | getOpen(): PlaceOpeningHoursPeriodDetail | setOpen(PlaceOpeningHoursPeriodDetail open): void |
| `close` | [`?PlaceOpeningHoursPeriodDetail`](../../doc/models/place-opening-hours-period-detail.md) | Optional | - | getClose(): ?PlaceOpeningHoursPeriodDetail | setClose(?PlaceOpeningHoursPeriodDetail close): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "open": {
    "day": 0.52,
    "time": "1700",
    "date": "date8",
    "truncated": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "close": {
    "date": "date4",
    "day": 26.5,
    "time": "time8",
    "truncated": false,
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

