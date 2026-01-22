
# Region Response

*This model accepts additional fields of type Object.*

## Structure

`RegionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Response` | [`ResponseRegionResponse`](../../doc/models/response-region-response.md) | Required | - | ResponseRegionResponse getResponse() | setResponse(ResponseRegionResponse response) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "response": {
    "region": "region6",
    "fleet_api_base_url": "fleet_api_base_url4",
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

