
# Api 1 Dx Vehicles Options Response

*This model accepts additional fields of type Object.*

## Structure

`Api1DxVehiclesOptionsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Response` | [`ResponseApi1DxVehiclesOptionsResponse`](../../doc/models/response-api-1-dx-vehicles-options-response.md) | Optional | - | ResponseApi1DxVehiclesOptionsResponse getResponse() | setResponse(ResponseApi1DxVehiclesOptionsResponse response) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "response": {
    "codes": [
      {
        "code": "code0",
        "displayName": "displayName0",
        "colorCode": "colorCode2",
        "isActive": false,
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

