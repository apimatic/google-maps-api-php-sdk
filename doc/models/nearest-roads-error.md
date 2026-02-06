
# Nearest Roads Error

*This model accepts additional fields of type array.*

## Structure

`NearestRoadsError`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | `float` | Required | This is the same as the HTTP status of the response. | getCode(): float | setCode(float code): void |
| `message` | `string` | Required | A short description of the error. | getMessage(): string | setMessage(string message): void |
| `status` | `string` | Required | An error such as `INVALID_ARGUMENT`. | getStatus(): string | setStatus(string status): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "code": 229.44,
  "message": "message6",
  "status": "status2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

