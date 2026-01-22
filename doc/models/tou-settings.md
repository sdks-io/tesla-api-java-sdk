
# Tou Settings

*This model accepts additional fields of type Object.*

## Structure

`TouSettings`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TariffContentV2` | `Object` | Optional | - | Object getTariffContentV2() | setTariffContentV2(Object tariffContentV2) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "tariff_content_v2": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

