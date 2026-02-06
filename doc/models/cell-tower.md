
# Cell Tower

Attributes used to describe a cell tower. The following optional fields are not currently used, but may be included if values are available: `age`, `signalStrength`, `timingAdvance`.

*This model accepts additional fields of type array.*

## Structure

`CellTower`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cellId` | `int` | Required | Unique identifier of the cell. On GSM, this is the Cell ID (CID); CDMA networks use the Base Station ID (BID). WCDMA networks use the UTRAN/GERAN Cell Identity (UC-Id), which is a 32-bit value concatenating the Radio Network Controller (RNC) and Cell ID. Specifying only the 16-bit Cell ID value in WCDMA networks may return inaccurate results. | getCellId(): int | setCellId(int cellId): void |
| `locationAreaCode` | `int` | Required | The Location Area Code (LAC) for GSM and WCDMA networks. The Network ID (NID) for CDMA networks. | getLocationAreaCode(): int | setLocationAreaCode(int locationAreaCode): void |
| `mobileCountryCode` | `int` | Required | The cell tower's Mobile Country Code (MCC). | getMobileCountryCode(): int | setMobileCountryCode(int mobileCountryCode): void |
| `mobileNetworkCode` | `int` | Required | The cell tower's Mobile Network Code. This is the MNC for GSM and WCDMA; CDMA uses the System ID (SID). | getMobileNetworkCode(): int | setMobileNetworkCode(int mobileNetworkCode): void |
| `age` | `?int` | Optional | The number of milliseconds since this cell was primary. If age is 0, the cellId represents a current measurement. | getAge(): ?int | setAge(?int age): void |
| `signalStrength` | `?float` | Optional | Radio signal strength measured in dBm. | getSignalStrength(): ?float | setSignalStrength(?float signalStrength): void |
| `timingAdvance` | `?float` | Optional | The timing advance value. | getTimingAdvance(): ?float | setTimingAdvance(?float timingAdvance): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "cellId": 42,
  "locationAreaCode": 136,
  "mobileCountryCode": 110,
  "mobileNetworkCode": 116,
  "age": 252,
  "signalStrength": 183.64,
  "timingAdvance": 53.38,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

