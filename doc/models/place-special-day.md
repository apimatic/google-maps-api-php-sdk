
# Place Special Day

*This model accepts additional fields of type array.*

## Structure

`PlaceSpecialDay`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `date` | `?string` | Optional | A date expressed in RFC3339 format in the local timezone for the place, for example 2010-12-31. | getDate(): ?string | setDate(?string date): void |
| `exceptionalHours` | `?bool` | Optional | True if there are exceptional hours for this day. If `true`, this means that there is at least one exception for this day. Exceptions cause different values to occur in the subfields of `current_opening_hours` and `secondary_opening_hours` such as `periods`, `weekday_text`, `open_now`. The exceptions apply to the hours, and the hours are used to generate the other fields. | getExceptionalHours(): ?bool | setExceptionalHours(?bool exceptionalHours): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "date": "date0",
  "exceptional_hours": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

