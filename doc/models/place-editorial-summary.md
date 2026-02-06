
# Place Editorial Summary

Contains a summary of the place. A summary is comprised of a textual overview, and also includes the language code for these if applicable. Summary text must be presented as-is and can not be modified or altered.

*This model accepts additional fields of type array.*

## Structure

`PlaceEditorialSummary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `overview` | `?string` | Optional | A medium-length textual summary of the place. | getOverview(): ?string | setOverview(?string overview): void |
| `language` | `?string` | Optional | The language of the previous fields. May not always be present. | getLanguage(): ?string | setLanguage(?string language): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "overview": "overview0",
  "language": "language0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

