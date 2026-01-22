
# Location 1

*This model accepts additional fields of type Object.*

## Structure

`Location1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Lat` | `Double` | Optional | - | Double getLat() | setLat(Double lat) |
| `MLong` | `Double` | Optional | - | Double getMLong() | setMLong(Double mLong) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "lat": 224.48,
  "long": 54.54,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

