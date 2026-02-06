
# Error Detail

*This model accepts additional fields of type array.*

## Structure

`ErrorDetail`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `mType` | `?string` | Optional | The type of error. | getMType(): ?string | setMType(?string mType): void |
| `message` | `?string` | Optional | A short description of the error. | getMessage(): ?string | setMessage(?string message): void |
| `reason` | `?string` | Optional | A reason for the error. | getReason(): ?string | setReason(?string reason): void |
| `domain` | `?string` | Optional | The domain in which the error occurred. | getDomain(): ?string | setDomain(?string domain): void |
| `metadata` | `?array` | Optional | Additional metadata about the error. | getMetadata(): ?array | setMetadata(?array metadata): void |
| `fieldViolations` | [`?(FieldViolation[])`](../../doc/models/field-violation.md) | Optional | A list of field violations. | getFieldViolations(): ?array | setFieldViolations(?array fieldViolations): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "message": "API key not valid. Please pass a valid API key.",
  "domain": "global",
  "reason": "badRequest",
  "@type": "@type6",
  "metadata": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

