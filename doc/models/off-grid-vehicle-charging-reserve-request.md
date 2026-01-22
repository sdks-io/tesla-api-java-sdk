
# Off Grid Vehicle Charging Reserve Request

*This model accepts additional fields of type Object.*

## Structure

`OffGridVehicleChargingReserveRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OffGridVehicleChargingReservePercent` | `int` | Required | - | int getOffGridVehicleChargingReservePercent() | setOffGridVehicleChargingReservePercent(int offGridVehicleChargingReservePercent) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "off_grid_vehicle_charging_reserve_percent": 228,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

