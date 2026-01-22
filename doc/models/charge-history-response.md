
# Charge History Response

*This model accepts additional fields of type Object.*

## Structure

`ChargeHistoryResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Response` | [`ResponseChargeHistoryResponse`](../../doc/models/response-charge-history-response.md) | Required | - | ResponseChargeHistoryResponse getResponse() | setResponse(ResponseChargeHistoryResponse response) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "response": {
    "charge_history": [
      {
        "charge_start_time": {
          "seconds": 206,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "charge_duration": {
          "seconds": 62,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "energy_added_wh": 56,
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
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

