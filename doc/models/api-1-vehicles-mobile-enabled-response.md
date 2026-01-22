
# Api 1 Vehicles Mobile Enabled Response

*This model accepts additional fields of type Object.*

## Structure

`Api1VehiclesMobileEnabledResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Response` | [`MobileEnabled`](../../doc/models/mobile-enabled.md) | Optional | - | MobileEnabled getResponse() | setResponse(MobileEnabled response) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "response": {
    "result": false,
    "reason": "reason4",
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

