
# Place Autocomplete Matched Substring

*This model accepts additional fields of type array.*

## Structure

`PlaceAutocompleteMatchedSubstring`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `length` | `float` | Required | Length of the matched substring in the prediction result text. | getLength(): float | setLength(float length): void |
| `offset` | `float` | Required | Start location of the matched substring in the prediction result text. | getOffset(): float | setOffset(float offset): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "length": 32.78,
  "offset": 119.32,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

