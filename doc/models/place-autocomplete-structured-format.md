
# Place Autocomplete Structured Format

*This model accepts additional fields of type array.*

## Structure

`PlaceAutocompleteStructuredFormat`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `mainText` | `string` | Required | Contains the main text of a prediction, usually the name of the place. | getMainText(): string | setMainText(string mainText): void |
| `mainTextMatchedSubstrings` | [`PlaceAutocompleteMatchedSubstring[]`](../../doc/models/place-autocomplete-matched-substring.md) | Required | Contains an array with `offset` value and `length`. These describe the location of the entered term in the prediction result text, so that the term can be highlighted if desired. | getMainTextMatchedSubstrings(): array | setMainTextMatchedSubstrings(array mainTextMatchedSubstrings): void |
| `secondaryText` | `?string` | Optional | Contains the secondary text of a prediction, usually the location of the place. | getSecondaryText(): ?string | setSecondaryText(?string secondaryText): void |
| `secondaryTextMatchedSubstrings` | [`?(PlaceAutocompleteMatchedSubstring[])`](../../doc/models/place-autocomplete-matched-substring.md) | Optional | Contains an array with `offset` value and `length`. These describe the location of the entered term in the prediction result text, so that the term can be highlighted if desired. | getSecondaryTextMatchedSubstrings(): ?array | setSecondaryTextMatchedSubstrings(?array secondaryTextMatchedSubstrings): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "main_text": "main_text2",
  "main_text_matched_substrings": [
    {
      "length": 174.72,
      "offset": 22.62,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "secondary_text": "secondary_text8",
  "secondary_text_matched_substrings": [
    {
      "length": 26.26,
      "offset": 178.36,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "length": 26.26,
      "offset": 178.36,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

