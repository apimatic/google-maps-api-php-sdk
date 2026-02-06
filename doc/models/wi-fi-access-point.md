
# Wi Fi Access Point

Attributes used to describe a WiFi access point.

*This model accepts additional fields of type array.*

## Structure

`WiFiAccessPoint`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `macAddress` | `string` | Required | The MAC address of the WiFi node. It's typically called a BSS, BSSID or MAC address. Separators must be `:` (colon). | getMacAddress(): string | setMacAddress(string macAddress): void |
| `signalStrength` | `?int` | Optional | The current signal strength measured in dBm. | getSignalStrength(): ?int | setSignalStrength(?int signalStrength): void |
| `signalToNoiseRatio` | `?int` | Optional | The current signal to noise ratio measured in dB. | getSignalToNoiseRatio(): ?int | setSignalToNoiseRatio(?int signalToNoiseRatio): void |
| `age` | `?int` | Optional | The number of milliseconds since this access point was detected. | getAge(): ?int | setAge(?int age): void |
| `channel` | `?int` | Optional | The channel over which the client is communication with the access point. | getChannel(): ?int | setChannel(?int channel): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "macAddress": "macAddress8",
  "signalStrength": 222,
  "signalToNoiseRatio": 164,
  "age": 30,
  "channel": 84,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

