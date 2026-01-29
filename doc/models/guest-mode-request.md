
# Guest Mode Request

*This model accepts additional fields of type Object.*

## Structure

`GuestModeRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Enable` | `boolean` | Required | Enable or disable Guest Mode | boolean getEnable() | setEnable(boolean enable) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "enable": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

