
# Geolocation Request

The request body must be formatted as JSON. The following fields are supported, and all fields are optional.

*This model accepts additional fields of type array.*

## Structure

`GeolocationRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `homeMobileCountryCode` | `?int` | Optional | The cell tower's Mobile Country Code (MCC). | getHomeMobileCountryCode(): ?int | setHomeMobileCountryCode(?int homeMobileCountryCode): void |
| `homeMobileNetworkCode` | `?int` | Optional | The cell tower's Mobile Network Code. This is the MNC for GSM and WCDMA; CDMA uses the System ID (SID). | getHomeMobileNetworkCode(): ?int | setHomeMobileNetworkCode(?int homeMobileNetworkCode): void |
| `radioType` | `?string` | Optional | The mobile radio type. Supported values are lte, gsm, cdma, and wcdma. While this field is optional, it should be included if a value is available, for more accurate results. | getRadioType(): ?string | setRadioType(?string radioType): void |
| `carrier` | `?string` | Optional | The carrier name. | getCarrier(): ?string | setCarrier(?string carrier): void |
| `considerIp` | `?string` | Optional | Specifies whether to fall back to IP geolocation if wifi and cell tower signals are not available. Defaults to true. Set considerIp to false to disable fall back. | getConsiderIp(): ?string | setConsiderIp(?string considerIp): void |
| `cellTowers` | [`?(CellTower[])`](../../doc/models/cell-tower.md) | Optional | The request body's cellTowers array contains zero or more cell tower objects. | getCellTowers(): ?array | setCellTowers(?array cellTowers): void |
| `wifiAccessPoints` | [`?(WiFiAccessPoint[])`](../../doc/models/wi-fi-access-point.md) | Optional | An array of two or more WiFi access point objects. | getWifiAccessPoints(): ?array | setWifiAccessPoints(?array wifiAccessPoints): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "homeMobileCountryCode": 172,
  "homeMobileNetworkCode": 120,
  "radioType": "radioType6",
  "carrier": "carrier4",
  "considerIp": "considerIp6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

