
# Charging Location

*This model accepts additional fields of type Object.*

## Structure

`ChargingLocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | - | String getName() | setName(String name) |
| `Type` | `String` | Optional | - | String getType() | setType(String type) |
| `DistanceMiles` | `Double` | Optional | - | Double getDistanceMiles() | setDistanceMiles(Double distanceMiles) |
| `Amenities` | `String` | Optional | - | String getAmenities() | setAmenities(String amenities) |
| `AvailableStalls` | `Integer` | Optional | - | Integer getAvailableStalls() | setAvailableStalls(Integer availableStalls) |
| `TotalStalls` | `Integer` | Optional | - | Integer getTotalStalls() | setTotalStalls(Integer totalStalls) |
| `SiteClosed` | `Boolean` | Optional | - | Boolean getSiteClosed() | setSiteClosed(Boolean siteClosed) |
| `BillingInfo` | `String` | Optional | - | String getBillingInfo() | setBillingInfo(String billingInfo) |
| `Location` | [`Location1`](../../doc/models/location-1.md) | Optional | - | Location1 getLocation() | setLocation(Location1 location) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "name": "name0",
  "type": "type0",
  "distance_miles": 123.84,
  "amenities": "amenities0",
  "available_stalls": 60,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

