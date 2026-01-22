
# Charging Sessions Data

*This model accepts additional fields of type Object.*

## Structure

`ChargingSessionsData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | [`List<ChargingSession>`](../../doc/models/charging-session.md) | Optional | - | List<ChargingSession> getData() | setData(List<ChargingSession> data) |
| `StatusCode` | `Integer` | Optional | - | Integer getStatusCode() | setStatusCode(Integer statusCode) |
| `StatusMessage` | `String` | Optional | - | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `Map<String, String>` | Optional | - | Map<String, String> getTimestamp() | setTimestamp(Map<String, String> timestamp) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "data": [
    {
      "id": "id0",
      "vin": "vin4",
      "model": "model8",
      "start_date_time": "start_date_time6",
      "stop_date_time": "stop_date_time2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id0",
      "vin": "vin4",
      "model": "model8",
      "start_date_time": "start_date_time6",
      "stop_date_time": "stop_date_time2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "id": "id0",
      "vin": "vin4",
      "model": "model8",
      "start_date_time": "start_date_time6",
      "stop_date_time": "stop_date_time2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "status_code": 188,
  "status_message": "status_message8",
  "timestamp": {
    "key0": "timestamp7",
    "key1": "timestamp8"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

