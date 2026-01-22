
# Charging Period

*This model accepts additional fields of type Object.*

## Structure

`ChargingPeriod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StartDateTime` | `String` | Optional | - | String getStartDateTime() | setStartDateTime(String startDateTime) |
| `Dimensions` | [`List<ChargingDimension>`](../../doc/models/charging-dimension.md) | Optional | - | List<ChargingDimension> getDimensions() | setDimensions(List<ChargingDimension> dimensions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "start_date_time": "start_date_time8",
  "dimensions": [
    {
      "type": "type6",
      "volume": 148.9,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "type": "type6",
      "volume": 148.9,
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
}
```

