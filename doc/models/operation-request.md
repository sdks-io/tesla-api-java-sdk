
# Operation Request

*This model accepts additional fields of type Object.*

## Structure

`OperationRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DefaultRealMode` | [`DefaultRealMode`](../../doc/models/default-real-mode.md) | Required | - | DefaultRealMode getDefaultRealMode() | setDefaultRealMode(DefaultRealMode defaultRealMode) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "default_real_mode": "autonomous",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

