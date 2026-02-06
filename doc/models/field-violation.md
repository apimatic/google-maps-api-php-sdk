
# Field Violation

*This model accepts additional fields of type array.*

## Structure

`FieldViolation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `field` | `string` | Required | The name of the invalid field. | getField(): string | setField(string field): void |
| `description` | `string` | Required | A short description of the error. | getDescription(): string | setDescription(string description): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "field": "field8",
  "description": "description4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

