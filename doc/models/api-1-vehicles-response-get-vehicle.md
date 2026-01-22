
# Api 1 Vehicles Response Get Vehicle

*This model accepts additional fields of type Object.*

## Structure

`Api1VehiclesResponseGetVehicle`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Response` | [`VehicleBase`](../../doc/models/vehicle-base.md) | Optional | - | VehicleBase getResponse() | setResponse(VehicleBase response) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "response": {
    "id": 206,
    "vehicle_id": 56,
    "vin": "vin6",
    "display_name": "display_name0",
    "access_type": "access_type4",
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

