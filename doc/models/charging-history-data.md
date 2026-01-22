
# Charging History Data

*This model accepts additional fields of type Object.*

## Structure

`ChargingHistoryData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<ChargingHistoryItem>`](../../doc/models/charging-history-item.md) | Required | - | List<ChargingHistoryItem> getData() | setData(List<ChargingHistoryItem> data) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "data": [
    {
      "sessionId": 186,
      "vin": "vin4",
      "siteLocationName": "siteLocationName6",
      "chargeStartDateTime": "2016-03-13T12:52:32.123Z",
      "chargeStopDateTime": "2016-03-13T12:52:32.123Z",
      "unlatchDateTime": "2016-03-13T12:52:32.123Z",
      "countryCode": "countryCode6",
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

