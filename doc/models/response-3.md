
# Response 3

*This model accepts additional fields of type Object.*

## Structure

`Response3`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DestinationCharging` | [`List<ChargingLocation>`](../../doc/models/charging-location.md) | Optional | - | List<ChargingLocation> getDestinationCharging() | setDestinationCharging(List<ChargingLocation> destinationCharging) |
| `Superchargers` | [`List<ChargingLocation>`](../../doc/models/charging-location.md) | Optional | - | List<ChargingLocation> getSuperchargers() | setSuperchargers(List<ChargingLocation> superchargers) |
| `Timestamp` | `Integer` | Optional | - | Integer getTimestamp() | setTimestamp(Integer timestamp) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "destination_charging": [
    {
      "name": "name8",
      "type": "type2",
      "distance_miles": 106.72,
      "amenities": "amenities8",
      "available_stalls": 140,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "name": "name8",
      "type": "type2",
      "distance_miles": 106.72,
      "amenities": "amenities8",
      "available_stalls": 140,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "name": "name8",
      "type": "type2",
      "distance_miles": 106.72,
      "amenities": "amenities8",
      "available_stalls": 140,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "superchargers": [
    {
      "name": "name0",
      "type": "type0",
      "distance_miles": 190.44,
      "amenities": "amenities0",
      "available_stalls": 64,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "timestamp": 194,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

