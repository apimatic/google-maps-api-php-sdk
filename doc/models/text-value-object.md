
# Text Value Object

An object containing a numeric value and its formatted text representation.

*This model accepts additional fields of type array.*

## Structure

`TextValueObject`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `text` | `string` | Required | String value. | getText(): string | setText(string text): void |
| `value` | `float` | Required | Numeric value. | getValue(): float | setValue(float value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "text": "text6",
  "value": 40.06,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

