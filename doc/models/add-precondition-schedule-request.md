
# Add Precondition Schedule Request

*This model accepts additional fields of type Object.*

## Structure

`AddPreconditionScheduleRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Lat` | `double` | Required | - | double getLat() | setLat(double lat) |
| `Lon` | `double` | Required | - | double getLon() | setLon(double lon) |
| `Id` | `int` | Required | - | int getId() | setId(int id) |
| `DaysOfWeek` | `String` | Optional | - | String getDaysOfWeek() | setDaysOfWeek(String daysOfWeek) |
| `PreconditionTime` | `Integer` | Optional | - | Integer getPreconditionTime() | setPreconditionTime(Integer preconditionTime) |
| `OneTime` | `Boolean` | Optional | - | Boolean getOneTime() | setOneTime(Boolean oneTime) |
| `Enabled` | `boolean` | Required | - | boolean getEnabled() | setEnabled(boolean enabled) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "lat": 87.82,
  "lon": 176.92,
  "id": 62,
  "days_of_week": "days_of_week8",
  "precondition_time": 70,
  "one_time": false,
  "enabled": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

