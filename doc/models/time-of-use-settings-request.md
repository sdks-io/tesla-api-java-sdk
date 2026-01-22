
# Time of Use Settings Request

*This model accepts additional fields of type Object.*

## Structure

`TimeOfUseSettingsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TouSettings` | [`TouSettings`](../../doc/models/tou-settings.md) | Required | - | TouSettings getTouSettings() | setTouSettings(TouSettings touSettings) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "tou_settings": {
    "tariff_content_v2": {
      "key1": "val1",
      "key2": "val2"
    },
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

