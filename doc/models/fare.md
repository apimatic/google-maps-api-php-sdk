
# Fare

The total fare for the route.

```
{
  "currency" : "USD",
  "value" : 6,
  "text" : "$6.00"
}
```

*This model accepts additional fields of type array.*

## Structure

`Fare`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `currency` | `string` | Required | An [ISO 4217 currency code](https://en.wikipedia.org/wiki/ISO_4217) indicating the currency that the amount is expressed in. | getCurrency(): string | setCurrency(string currency): void |
| `value` | `float` | Required | The total fare amount, in the currency specified. | getValue(): float | setValue(float value): void |
| `text` | `string` | Required | The total fare amount, formatted in the requested language. | getText(): string | setText(string text): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "currency": "USD",
  "value": 233.4,
  "text": "$6.00",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

