
# Add Charge Schedule Request

*This model accepts additional fields of type Object.*

## Structure

`AddChargeScheduleRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Lat` | `double` | Required | - | double getLat() | setLat(double lat) |
| `Lon` | `double` | Required | - | double getLon() | setLon(double lon) |
| `Id` | `int` | Required | - | int getId() | setId(int id) |
| `DaysOfWeek` | `String` | Optional | - | String getDaysOfWeek() | setDaysOfWeek(String daysOfWeek) |
| `StartEnabled` | `Boolean` | Optional | - | Boolean getStartEnabled() | setStartEnabled(Boolean startEnabled) |
| `StartTime` | `Integer` | Optional | - | Integer getStartTime() | setStartTime(Integer startTime) |
| `EndEnabled` | `Boolean` | Optional | - | Boolean getEndEnabled() | setEndEnabled(Boolean endEnabled) |
| `EndTime` | `Integer` | Optional | - | Integer getEndTime() | setEndTime(Integer endTime) |
| `OneTime` | `Boolean` | Optional | - | Boolean getOneTime() | setOneTime(Boolean oneTime) |
| `Enabled` | `boolean` | Required | - | boolean getEnabled() | setEnabled(boolean enabled) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "lat": 196.62,
  "lon": 29.72,
  "id": 190,
  "days_of_week": "days_of_week8",
  "start_enabled": false,
  "start_time": 214,
  "end_enabled": false,
  "end_time": 174,
  "enabled": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

