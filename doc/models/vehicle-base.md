
# Vehicle Base

*This model accepts additional fields of type Object.*

## Structure

`VehicleBase`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `Integer` | Optional | - | Integer getId() | setId(Integer id) |
| `VehicleId` | `Integer` | Optional | - | Integer getVehicleId() | setVehicleId(Integer vehicleId) |
| `Vin` | `String` | Optional | - | String getVin() | setVin(String vin) |
| `DisplayName` | `String` | Optional | - | String getDisplayName() | setDisplayName(String displayName) |
| `AccessType` | `String` | Optional | - | String getAccessType() | setAccessType(String accessType) |
| `State` | `String` | Optional | - | String getState() | setState(String state) |
| `InService` | `Boolean` | Optional | - | Boolean getInService() | setInService(Boolean inService) |
| `CalendarEnabled` | `Boolean` | Optional | - | Boolean getCalendarEnabled() | setCalendarEnabled(Boolean calendarEnabled) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "id": 126,
  "vehicle_id": 120,
  "vin": "vin8",
  "display_name": "display_name4",
  "access_type": "access_type0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

