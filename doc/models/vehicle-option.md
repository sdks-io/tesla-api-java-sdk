
# Vehicle Option

*This model accepts additional fields of type Object.*

## Structure

`VehicleOption`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `String` | Optional | - | String getCode() | setCode(String code) |
| `DisplayName` | `String` | Optional | - | String getDisplayName() | setDisplayName(String displayName) |
| `ColorCode` | `String` | Optional | - | String getColorCode() | setColorCode(String colorCode) |
| `IsActive` | `Boolean` | Optional | - | Boolean getIsActive() | setIsActive(Boolean isActive) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "code": "code2",
  "displayName": "displayName8",
  "colorCode": "colorCode4",
  "isActive": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

