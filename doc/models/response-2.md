
# Response 2

*This model accepts additional fields of type Object.*

## Structure

`Response2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Signaling` | [`Signaling`](../../doc/models/signaling.md) | Required | - | Signaling getSignaling() | setSignaling(Signaling signaling) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "signaling": {
    "enabled": false,
    "subscribe_connectivity": false,
    "use_auth_token": false,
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

