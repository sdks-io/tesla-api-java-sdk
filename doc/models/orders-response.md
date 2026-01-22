
# Orders Response

*This model accepts additional fields of type Object.*

## Structure

`OrdersResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Response` | [`List<ResponseOrdersResponse>`](../../doc/models/response-orders-response.md) | Required | - | List<ResponseOrdersResponse> getResponse() | setResponse(List<ResponseOrdersResponse> response) |
| `Count` | `int` | Required | - | int getCount() | setCount(int count) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "response": [
    {
      "vehicleMapId": 242,
      "referenceNumber": "referenceNumber4",
      "vin": "vin6",
      "orderStatus": "orderStatus8",
      "orderSubstatus": "orderSubstatus4",
      "modelCode": "modelCode8",
      "countryCode": "countryCode4",
      "locale": "locale8",
      "mktOptions": "mktOptions4",
      "isB2b": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "count": 168,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

