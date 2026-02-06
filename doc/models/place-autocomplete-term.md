
# Place Autocomplete Term

*This model accepts additional fields of type array.*

## Structure

`PlaceAutocompleteTerm`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `value` | `string` | Required | The text of the term. | getValue(): string | setValue(string value): void |
| `offset` | `float` | Required | Defines the start position of this term in the description, measured in Unicode characters | getOffset(): float | setOffset(float offset): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "value": "value6",
  "offset": 244.56,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

