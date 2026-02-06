
# Error Object

*This model accepts additional fields of type array.*

## Structure

`ErrorObject`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `code` | `float` | Required | This is the same as the HTTP status of the response. | getCode(): float | setCode(float code): void |
| `message` | `string` | Required | A short description of the error. | getMessage(): string | setMessage(string message): void |
| `errors` | [`ErrorDetail[]`](../../doc/models/error-detail.md) | Required | A list of errors which occurred. Each error contains an identifier for the type of error and a short description. | getErrors(): array | setErrors(array errors): void |
| `status` | `?string` | Optional | A status code that indicates the error type. | getStatus(): ?string | setStatus(?string status): void |
| `details` | [`?(ErrorDetail[])`](../../doc/models/error-detail.md) | Optional | Additional details about the error. | getDetails(): ?array | setDetails(?array details): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "code": 250.76,
  "message": "message8",
  "errors": [
    {
      "message": "API key not valid. Please pass a valid API key.",
      "domain": "global",
      "reason": "badRequest",
      "@type": "@type2",
      "metadata": {
        "key1": "val1",
        "key2": "val2"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "status": "status0",
  "details": [
    {
      "@type": "@type2",
      "message": "message0",
      "reason": "reason6",
      "domain": "domain6",
      "metadata": {
        "key1": "val1",
        "key2": "val2"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "@type": "@type2",
      "message": "message0",
      "reason": "reason6",
      "domain": "domain6",
      "metadata": {
        "key1": "val1",
        "key2": "val2"
      },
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

